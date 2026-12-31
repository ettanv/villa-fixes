# Villa fixes

Four patches for [Villa](https://github.com/ScrollPrize/villa), the software people use to trace and read the Herculaneum scrolls. Made for the [Vesuvius Challenge](https://scrollprize.org).

| | Before | After |
|---|---|---|
| [1. Exact renders](#1-exact-renders) | 442 of 601 million values differ from the released layers | none differ |
| [2. Keep detail on resume](#2-keep-detail-on-resume) | 560,196 finished points moved | none moved |
| [3. Stay in range](#3-stay-in-range) | 46 of 46 runs went outside the limits | none did |
| [4. Open published readers](#4-open-published-readers) | two ink models refuse to load | both load |

## Using them

They apply to Villa at `521da2e` (29 December 2026), one at a time or all together.

```bash
git clone https://github.com/ScrollPrize/villa
git clone https://github.com/ettanv/villa-fixes
cd villa && git checkout 521da2e
git apply ../villa-fixes/patches/all.patch      # or just one of them
```

Then build Villa as usual. If you want both 2 and 3, use `all.patch`, because they touch the same lines.

## 1. Exact renders

Ink models are trained on layers that an older version of Villa rendered. Today's version gives slightly different values for the same surface ([#3093](https://github.com/ScrollPrize/villa/issues/3093)), so two ink maps can differ before any model gets involved.

This adds two options to `vc_render_tifxyz`. `--canonical-grid` gives back exactly the layers that were released. `--slice-window 5:22` writes only the layers a model needs.

![The released layer, today's render, an earlier patch and this one](images/exact-renders.png)

*Orange marks every place where the render differs from the released one.*

Checked on 107 pieces from 11 scrolls and a fragment. It runs on the CPU, and is slower than the earlier patch (0.67 s against 0.42 s for a 1024 × 1024 piece). Without the options nothing changes.

## 2. Keep detail on resume

When you resume growing a surface at a coarser scale, Villa replaced the detail you already had with a smoothed version. Now the old points stay where they are, unless the solver really moves that part.

Checked on 38 surfaces from five scrolls. The catch: the join between old and new can stretch. At the coarsest scale, edges longer than 40 voxels went from 158 to 8,117, so look at the join before you keep going.

## 3. Stay in range

If you tell the surface grower to stay between two heights (`z_min`, `z_max`), it checked where it started from but not where it ended up. Now new points outside the range are dropped.

![Points of a grown surface before and after](images/stay-in-range.png)

*The green band is the range that was asked for.*

Checked at 23 places on nine scrolls, with two builds each. The catch: you usually end up with less surface inside the range, about 70% of what you had before.

## 4. Open published readers

A saved ink model carries the settings it was trained with, and Villa refuses to load it if it doesn't know one of them, even one that only matters for training. Reader v4 and Rectina m6 both fail that way. Now they load with a warning. Models that already worked give exactly the same output as before.

## Tests

2, 3 and 4 come with tests that fail on Villa as it is and pass with the patch.

```bash
# 4, needs torch, pytest and pyyaml
PYTHONPATH=vesuvius/src python -m pytest vesuvius/tests/ink_detection/test_checkpoint_foundation.py

# 2 and 3
cmake -S volume-cartographer -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DVC_TESTING=ON
cmake --build build --target test_growth_scale_resume_detail test_growpatch_coordinate_bounds
ctest --test-dir build -R "growth_scale_resume_detail|growpatch_coordinate_bounds"
```

The numbers for each piece, surface and run are in [`results/`](results). Nobody outside this project has checked them yet.

## Licence and credits

[MIT](LICENSE). The patches change Villa, which has [its own MIT licence](LICENSE-villa). Pictures come from Vesuvius Challenge data (CC BY-NC 4.0).

For the first fix, allanon2 reported the problem, andreaenea0 worked out how the old version sampled, and tomfrengi1 wrote the earlier patch this one extends.

By Ettan Tau Vaid. AI assistants (Claude, Perplexity and OpenAI Codex) wrote most of the code and ran most of the experiments.
