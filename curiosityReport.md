## Topic

I chose to research Bazel, a build tool used at companies with large codebases.
While I interned at Lucid, we used Bazel as our build system but I never quite
understood how it worked, or why it was necessary. Bazel allows a company to
build their programs quickly and deterministically. I think it's really
interesting because Bazel unlocks parallel builds and allows large monorepos to
"work".

## Research

I had explored Bazel while at my internship and read parts of the book *Software
Engineering at Google* which contains a dedicated chapter about build systems. 
I also watched BazelCon videos and read documents from engineering blogs at
other companies to see how they were using Bazel. I talked with AI to bounce a
few ideas off of it and test my understanding.

## Background
Bazel is the open source port of an internal tool called Blaze that was created
at Google. In 2006, Google ran into scaling issues with its codebase. They had
hundreds of engineers pushing code, but their makefiles were struggling under
the weight of the codebase and they had consistency issues across developer
machines and servers. They wrote Blaze for determinism and speed. Work is cached
so no repetition is performed and builds are bit for bit identical across
different machines. In the words of Erik Kuefler, the author of the build systems chapter in 
*Software Engineering at Google*, "Bazel’s main objective is to avoid having to
choose between speed and correctness, providing a build system structured to
ensure that it’s always possible to build code efficiently and consistently." 


## Current State


Large scale build systems at companies now use remote clusters and aggressive
caching.  When you build something via bazel, the client on your machine uses a
merkle tree to quickly see what files have changed, then builds up a dep graph
to see what those changed files affect, then calls on the remote cluster to
begin building the targets. Builds can be parallelized as long as the
dependency graph is tree-like and not a linked list.  For example, if targets A
and B both depend on C but not on each other, then if C changes, both A and B
can be built at the same time. But if A depends on B and B depends on C, then
there is a chain of dependencies that cannot be changed. If a dependency has not
been changed, then it can be found in the cache where it's pulled from and the
precompiled asset is used to build the next target. Your builds are also only
as fast as the longest path through your dependencies, or the critical path.
Actions are triggered locally to ensure the correct dependency ordering. This
parallelism unlocks huge concurrency gains, allowing changes to compile
quickly.


## Experiment

### Parallelization

To see parallel builds in action, I made a small Bazel project (Bazel 9.3.3,
installed with Homebrew) with three C++ classes, each in its own target:

- `B` is the shared base class.
- `A` depends on `B` (it has a `B` member).
- `C` depends on `B` (it has a `B` member).

`A` and `C` do not depend on each other, so the dependency graph looks like this:

```
  A     C
   \   /
     B
```

Bazel has to build `B` first. Once `B` is done, `A` and `C` are both ready and
can be compiled at the same time. This is the full `BUILD.bazel` file, which
declares one `cc_library` per class:

```python
load("@rules_cc//cc:defs.bzl", "cc_library")

# Makes a.cpp / c.cpp take a measurable amount of time to compile.
BURN = [
    "BURN_ITERATIONS=3000000",
]
BURN_COPTS = ["-fconstexpr-steps=1000000000"]

# B: the shared base. A and C both depend on it.
cc_library(
    name = "b",
    srcs = ["b.cpp"],
    hdrs = ["b.h"],
)

# A -> B
cc_library(
    name = "a",
    srcs = ["a.cpp"],
    hdrs = ["a.h"],
    copts = BURN_COPTS,
    local_defines = BURN,
    deps = [":b"],
)

# C -> B
cc_library(
    name = "c",
    srcs = ["c.cpp"],
    hdrs = ["c.h"],
    copts = BURN_COPTS,
    local_defines = BURN,
    deps = [":b"],
)
```

`BURN_ITERATIONS` and the `-fconstexpr-steps` flag are what make `a.cpp` and
`c.cpp` slow to compile. They are set only on `a` and `c`, and `b` is left fast.

The classes are tiny and print nothing, since the point is the build and not the
program. Files this small compile in milliseconds, so there would be no speedup
to measure. To fix that, `a.cpp` and `c.cpp` each contain a `constexpr` loop that
runs at compile time. It makes each of them take about 3.6 seconds to compile and
does not change the classes.

I ran `bazel build //:a //:c` from a clean state (`bazel clean`) twice. The first
run was limited to one job at a time (`--jobs=1`), and the second was allowed
four (`--jobs=4`) on an 11 core machine:

| Command                              | Elapsed time |
|--------------------------------------|--------------|
| `bazel build //:a //:c --jobs=1`     | 8.9s         |
| `bazel build //:a //:c --jobs=4`     | 5.0s         |

With one job, Bazel compiles `B`, then `A`, then `C` one after the other. With
more jobs, it compiles `B` first and then `A` and `C` at the same time. That
made the build about 1.8x faster. Bazel also reported the critical path as
about 3.8 seconds in both runs. That is `B` plus one of the slow compiles, which
is the shortest the build can possibly be, because `A` and `C` can't start until
`B` is done. The parallel run was close to that limit, and the serial run was
not.

### Scaling to more targets

To see how far the parallelism goes, I made a second project with `B` and eight
leaf targets (`leaf_1` to `leaf_8`) that each depend on `B` and nothing else.
Each leaf takes about 3.6 seconds to compile, the same as `A` and `C` before.
This is its `BUILD.bazel`:

```python
load("@rules_cc//cc:defs.bzl", "cc_library")

# Makes each leaf take a measurable amount of time to compile.
BURN = [
    "BURN_ITERATIONS=3000000",
]
BURN_COPTS = ["-fconstexpr-steps=1000000000"]

# B: the shared base. Every leaf depends on it.
cc_library(
    name = "b",
    srcs = ["b.cpp"],
    hdrs = ["b.h"],
)

# leaf_1 .. leaf_8 -> B. None of the leaves depend on each other.
[
    cc_library(
        name = "leaf_%d" % i,
        srcs = ["leaf_%d.cpp" % i],
        hdrs = ["leaf_%d.h" % i],
        copts = BURN_COPTS,
        local_defines = BURN,
        deps = [":b"],
    )
    for i in range(1, 9)
]
```

I ran `bazel build //:all --jobs=N` from a clean state (`bazel clean`) for each
value of N, on the same 11 core machine:

| Jobs | Elapsed time | Speedup vs. 1 job |
|------|--------------|-------------------|
| 1    | 31.2s        | 1.0x              |
| 2    | 16.2s        | 1.9x              |
| 4    | 8.8s         | 3.5x              |
| 8    | 5.7s         | 5.5x              |
| 16   | 5.6s         | 5.6x              |

The time roughly halves each time the jobs double, until 8 jobs. After that,
adding more jobs does nothing, because there are only eight leaves to compile at
once. Each configuration was run one time, so the exact numbers will vary a bit
between runs.

### Reproduction steps

These steps were run on an Apple Silicon Mac with Homebrew installed. Bazel needs
a C++ compiler, which comes with the Xcode command line tools
(`xcode-select --install`). I used Bazel 9.3.3. Run the commands in any empty
folder. Both projects are created from the commands below, except for the
`BUILD.bazel` files, which are shown in the two sections above.

**1. Install Bazel**

```bash
brew install bazel
bazel --version
```

**2. Parallelization demo (A and C depend on B)**

```bash
mkdir bazel-demo && cd bazel-demo

cat > MODULE.bazel <<'EOF'
module(name = "bazel_demo")

bazel_dep(name = "rules_cc", version = "0.2.17")
EOF

cat > b.h <<'EOF'
#pragma once

class B {
 public:
  int value() const;
};
EOF

cat > b.cpp <<'EOF'
#include "b.h"

int B::value() const { return 1; }
EOF

cat > a.h <<'EOF'
#pragma once

#include "b.h"

class A {
 public:
  int value() const;

 private:
  B b_;
};
EOF

cat > a.cpp <<'EOF'
#include "a.h"

// Compile-time busy work so the compile step takes a noticeable amount of time.
constexpr int burn(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i) s += i % 7;
  return s;
}
static_assert(burn(BURN_ITERATIONS) > 0);

int A::value() const { return b_.value() + 1; }
EOF

cat > c.h <<'EOF'
#pragma once

#include "b.h"

class C {
 public:
  int value() const;

 private:
  B b_;
};
EOF

cat > c.cpp <<'EOF'
#include "c.h"

// Compile-time busy work so the compile step takes a noticeable amount of time.
constexpr int burn(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i) s += i % 7;
  return s;
}
static_assert(burn(BURN_ITERATIONS) > 0);

int C::value() const { return b_.value() + 2; }
EOF
```

Now save the `BUILD.bazel` from the "Parallelization" section above into this
folder. Then run the builds:

```bash
# Warm up. This starts the Bazel server and downloads rules_cc once, so that
# setup time is not counted in the timings below.
bazel build //:b --noshow_progress

bazel clean
bazel build //:a //:c --jobs=1 --noshow_progress
bazel clean
bazel build //:a //:c --jobs=4 --noshow_progress
```

Each build prints a line like `INFO: Elapsed time: 9.069s, Critical Path: 3.94s`.
That is the number in the table. On my machine the `--jobs=1` build took about
9s and the `--jobs=4` build took about 5s. Your times will differ with your
hardware, but `--jobs=4` should be clearly faster.

**3. Scaling demo (eight leaves depend on B)**

```bash
cd ..
mkdir bazel-demo-scaling && cd bazel-demo-scaling
cp ../bazel-demo/MODULE.bazel ../bazel-demo/b.h ../bazel-demo/b.cpp .

for i in 1 2 3 4 5 6 7 8; do
  cat > leaf_$i.h <<EOF
#pragma once

#include "b.h"

class Leaf$i {
 public:
  int value() const;

 private:
  B b_;
};
EOF
  cat > leaf_$i.cpp <<EOF
#include "leaf_$i.h"

// Compile-time busy work so the compile step takes a noticeable amount of time.
constexpr int burn(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i) s += i % 7;
  return s;
}
static_assert(burn(BURN_ITERATIONS) > 0);

int Leaf$i::value() const { return b_.value() + $i; }
EOF
done
```

Now save the `BUILD.bazel` from the "Scaling to more targets" section above into
this folder. Then run the builds:

```bash
bazel build //:b --noshow_progress

for j in 1 2 4 8 16; do
  bazel clean
  echo "== --jobs=$j"
  bazel build //:all --jobs=$j --noshow_progress
done
```

Again, the `Elapsed time` line of each build is the number in the table. The time
should roughly halve each time the jobs double, and stop improving once the jobs
reach 8.

## Conclusion
I learned that for small codebases, Bazel simply is not necessary. The overhead
of the client and the added complexity simply do not make it worth it. For large
codebases, it's a must since it unlocks rapid iteration and testing. If you
cannot quickly test changes, this makes your development work slow. The critical
path also sets the lower bound on build times, you cannot parallelize the
critical path and it will only be as fast as each individual action. You also
reach diminishing gains if you have more concurrent jobs than you have leaves in
your dependency graph, since you will always have open job slots that are not
utilized.