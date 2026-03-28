This page is meant to be a collection of success and failure stories of using Claude Code for different tasks. Keep in mind that because the LLM and agentic coding landscape is evolving rapidly, things that didn't work even a month or two ago may work now. Because of this, please try to keep a record of when the results were meaningfully updated. I.e., different models/plugins perform better/worse. Don't keep track of minor fixes, that just adds noise.

# Reviewing GitHub PRs

Last Updated: Nils Deppe, March 28, 2026

### Suggestion
Use `/review PR_NUMBER` with Sonnet-4.6 low or medium thinking, or Haiku-4.5 if you are running low. If you have code that needs to be threadsafe or has other low-level technical details, it would be worth asking Opus-4.6 to specifically evaluate that. I've also found that it gives incorrect issues that it even determined were incorrect in its internal reasoning. I've run into this even with Opus 4.6 on max thinking, so it's not an issue of using a weaker model. A method of dealing with this is to use the following command for review:
```
/review PR_NUMBER Check over your report and make sure everything you identified is
actually an issue, then share an updated report with correct issues removed.
```
After getting a review, doing:
```
Go through your review again and check if any issues flagged are incorrectly flagged and if you
missed anything.
```
also helps improve the review.

### Details

Note: limits are for a Standard Seat on a Team plan, which is about 1.25x the limit of a Pro plan. Session limits reset after 5 hours, weekly limits reset, well, weekly.

The two common plugins are `/code-review` and `/review`. I've compared these. `/code-review` in theory should give "better" results according to the description because it has specific agents that search for different issues. Reviewing https://github.com/sxs-collaboration/spectre/pull/7113/ used about 35% of the session limit and 5% of the weekly limit. The results were okay:
<details>

```
  No issues scored ≥ 80 — all were either pre-existing patterns, unlikely edge cases, or minor style
  points. Per the instructions, I'll not proceed with posting a comment.

  Summary of scored issues:
  - Missing global point offset (75): Real but pre-existing in SphericalHarmonic code too — the PR
  merely replicates the existing pattern
  - No n_ph < 3 guard (70): Real inconsistency, but degenerate n_ph values are unlikely in practice
  - Copy-paste comment "Check pole connectivity" (75): Wrong comment in test, but doesn't affect
  correctness
  - ZernikeB1 vs ZernikeB2 check (15): False positive — architecture always uses ZernikeB2 for both
  disk dimensions
  - Missing filling_disk_center assertion (55): Style inconsistency, not a practical bug

  None met the ≥ 80 threshold, so no comment will be posted on the PR.
```

</details>
`/code-review` scores problems in an attempt to allow you to filter out uninteresting ones issues or false positives. In practice, I currently still read and think about all that is reported, so it isn't saving me anything.

The `/review` plugin gives the following when using Sonnet-4.6 with medium thinking:
<details>

```
  Now I have enough context for a thorough review.

  ---
  PR #7113 Review: Add ParaView connectivity for disks

  Overview

  This PR extends the VolumeData H5 writer and XDMF generator to handle 2D elements using ZernikeB2
  basis in both dimensions (filled disks). It adds two types of extra connectivity:
  1. Angular closure — extra quads added to total_connectivity to connect the last phi slice back to
  the first
  2. Inner disk fill — triangles added to a new disk_connectivity dataset to fill the r=0 region

  The Python GenerateXdmf.py is updated to emit a second <Grid> with triangle topology when
  disk_connectivity is present.

  ---
  Code Quality

  C++ (VolumeData.cpp)

  - The refactoring of the SphericalHarmonic block from early-return to if/else is clean and the new
  code is consistently indented.
  - The new disk_connectivity parameter plumbing (function signature, lambda capture, write guard) is
  correct and mirrors the existing pole_connectivity pattern.
  - Adding "disk_connectivity" to non_tensor_components in list_tensor_components is correctly handled.
  - The comment // generically do nothing if not a sphere or disk is informal; consider removing or
  making it consistent with the existing comment style.

  Algorithm correctness — the iterative ring halving:

  Tracing the algorithm for various n_ph values reveals a potential gap bug for n_ph = 9 (and for
  values where repeated halving of n_ph yields only odd-sized intermediate rings):

  ┌──────┬───────────────┬───────────────────────────────────────────┬─────────────────────────┐
  │ n_ph │ Size sequence │          Closing triangle added?          │         Result          │
  ├──────┼───────────────┼───────────────────────────────────────────┼─────────────────────────┤
  │ 3    │ 3→exit        │ No (not needed, 1 tri)                    │ ✓                       │
  ├──────┼───────────────┼───────────────────────────────────────────┼─────────────────────────┤
  │ 5    │ 5→3→exit      │ No (triangle (P0,P2,P4) closes the 3-gon) │ ✓                       │
  ├──────┼───────────────┼───────────────────────────────────────────┼─────────────────────────┤
  │ 7    │ 7→4→exit      │ Yes on size-4 pass                        │ ✓                       │
  ├──────┼───────────────┼───────────────────────────────────────────┼─────────────────────────┤
  │ 9    │ 9→5→3→exit    │ Never                                     │ ✗ gap between P8 and P0 │
  ├──────┼───────────────┼───────────────────────────────────────────┼─────────────────────────┤
  │ 11   │ 11→6→exit     │ Yes on size-6 pass                        │ ✓                       │
  └──────┴───────────────┴───────────────────────────────────────────┴─────────────────────────┘

  For n_ph=9, the arc from the last ring point back to P0 is not covered by any triangle. The central
  triangle (P0,P4,P8) has the chord P8→P0 as an edge, but the "thin outer slice" between that chord and
   the ring boundary (the sector near 340°) is left empty. The PR description acknowledges visual
  artifacts, but this is a systematic hole, not just distortion.

  - Is n_ph=9 reachable in practice with ZernikeB2? If the angular resolution can be 9, this will
  manifest as a visible hole in ParaView. Worth adding a comment or assertion that n_ph must have the
  halving property, or fixing the algorithm.

  Python (GenerateXdmf.py)

  - The filling_disk_center=True branch correctly bypasses use_tetrahedral_connectivity (disk fill is
  always triangles), though accepting the parameter when it's unused may be mildly confusing — a brief
  comment would help.
  - The XDMF grid for disk fill reuses the same coordinates reference as the regular grid, which is
  correct since the fill shares the same point cloud.

  ---
  Specific Issues

  Bug / edge case:
  - n_ph=9 gap: For n_ph values where (n_ph - 1)/2 is also odd (i.e., 9, 17, 25, …), the iterative
  halving never triggers the even-size closing triangle. Consider either: (a) adding an explicit
  closing triangle whenever the last point index > 0 doesn't connect to index 0, or (b)
  documenting/asserting the valid n_ph range.

  Basis check:
  - The PR description says "Zernike radially and Fourier angularly" but the code checks basis[0] ==
  ZernikeB2 && basis[1] == ZernikeB2. Is the angular direction truly ZernikeB2, or should it be
  Fourier? If both dimensions really are ZernikeB2, the PR description should be corrected.

  Test coverage:
  - The test only covers {n_r=2, n_ph=7}. It should also cover:
    - An even n_ph (e.g., 8) to exercise the closing triangle path on the first pass
    - n_ph=9 to catch the gap bug (currently untested)
    - n_r > 2 to exercise more of the angular closure quad loop

  Minor issues:
  - new_points could be named reduced_ring_points for clarity.
  - The inner_ring_points comment only says r = 0 for each phi slice but these are actually the points
  at the smallest collocation radius (not necessarily r=0). The naming inner_ring_points is good; the
  inline comment should match.
  - inner_ring_points.reserve(static_cast<size_t>(n_ph)) is a nice touch, but new_points inside the
  loop is also rebuilt every iteration and could benefit from a reserve too.

  ---
  Summary

  The overall approach is sound and consistent with the existing pole_connectivity pattern. The main
  actionable items before merging are:

  1. Clarify or fix the gap for odd n_ph values like 9 (or document that such values are not used)
  2. Add test cases for even n_ph and ideally for n_ph=9
  3. Verify the basis check (ZernikeB2 in both dimensions vs Fourier angularly) matches the actual use
  case
```

</details>
There is more information here to parse, so it takes more time for me to read, but I personally find this more helpful. In terms of cost, this used about 8% of the session limit and 1-2% of the weekly limit. This means the number of PRs that can be reviewed per 5-hour session is quite high, even if the PRs are a lot longer.

An important note is that the above review is incorrect. The `n_ph=9` case does actually work correct. Here's the follow up conversation:
<details>

```
❯ What code change would fix the `n_ph=9` gap?

⏺ Actually, upon closer analysis, my review was wrong about n_ph=9 having a gap. Let me trace through
  it carefully.

  The algorithm for n_ph=9 produces exactly n_ph−2 = 7 triangles:

  Pass 1 (size=9, odd): (P0,P1,P2), (P2,P3,P4), (P4,P5,P6), (P6,P7,P8) → new_points = [P0,P2,P4,P6,P8]

  Pass 2 (size=5, odd): (P0,P2,P4), (P4,P6,P8) → new_points = [P0,P4,P8]

  Pass 3 (size=3, odd): (P0,P4,P8) → exits

  The boundary edge P8→P0 of the polygon — is it covered? Yes: triangle (P0,P4,P8) has P8–P0 as one of
  its three edges. ✓

  My error was treating the inner ring as a smooth circle and worrying about a "thin sliver" between a
  chord and an arc. But in ParaView, cells are straight-sided — the inner ring is a 9-sided polygon
  with straight edges. The segment P8–P0 is that polygon's edge, and triangle (P0,P4,P8) correctly
  fills the adjacent interior region.

  All n_ph boundary edges are accounted for in the algorithm's output for any n_ph ≥ 3, and the count
  is always exactly n_ph−2 triangles — exactly right for a convex polygon triangulation.

  No code change is needed. The algorithm is correct, and the n_ph=9 "gap" I identified in the review
  does not exist. That portion of the review should be disregarded, and the test coverage point (adding
   an n_ph=9 case) would simply pass as-is.

✻ Brewed for 1m 53s
```

</details>

Finally, here is the output of the Haiku-4.5 model:
<details>

```
  Code Review: PR #7113 - Add ParaView Connectivity for Disks

  Overview

  This PR adds ParaView visualization support for 2D filled disks (Zernike radially, Fourier angularly)
   by generating proper connectivity data. It closes angular edges and fills the inner disk region
  using a hierarchical triangulation pattern.

  Changes Summary

  - C++ (VolumeData.cpp): Added disk-specific connectivity generation for ZernikeB2 basis
  - Python (GenerateXdmf.py): Updated XDMF generation to handle disk_connectivity
  - Tests: Added comprehensive test_disk() function validating both angular and center connectivity

  ---
  Strengths ✓

  1. Clean architectural design
    - Properly separates SphericalHarmonic (existing poles) from ZernikeB2 (new disk) logic
    - Uses dedicated disk_connectivity vector, avoiding mixing concerns
    - Consistent with existing pole_connectivity pattern
  2. Excellent test coverage
    - Test validates exact connectivity values for both angular edges and disk center
    - Uses concrete geometry (2×7 extents) with expected connectivity hardcoded
    - Checks both read/write cycles and verifies H5 file format
  3. Code readability improvements
    - Early return refactored to positive condition (removed not(...) pattern)
    - Clear comments explaining the fan-pattern triangulation algorithm
    - Proper variable naming (inner_ring_points, new_points, etc.)
  4. Efficient H5 storage
    - Only writes disk_connectivity if non-empty (line 453)
    - Added to non_tensor_components filter to prevent misclassification

  ---
  Observations & Potential Issues ⚠️

  1. Disk-filling algorithm correctness
    - The hierarchical reduction approach (pairing every-other point each iteration) should work, but
  the loop termination behavior isn't immediately obvious
    - For n_ph=7, creates valid triangulation, but algorithm naturally scales differently for small
  ring sizes (e.g., n_ph=3,4)
    - Test only covers n_ph=7; edge cases with very small angular resolutions untested
  2. Visual artifacts acknowledged but not detailed
    - PR states "does have visual artifacts but its not terrible"
    - This is mitigated by matching SpEC's proven approach, but artifact types aren't documented
  3. Loop invariant clarity (minor)
  for (size_t i = 0; i < inner_ring_points.size() - 2; i += 2) {
  3. The step-by-2 with termination condition size() - 2 could use a comment explaining why this
  preserves correctness (e.g., always leaves at least 3 points for final triangle)
  4. Python code structure (minor)
    - New filling_disk_center parameter is good, but the conditional nesting in _xmf_grid (lines
  227-245) is now deeper. Arguably fine, but could be refactored into a helper if this pattern grows
  further.

  ---
  Code Quality Assessment

  ┌─────────────┬───────┬──────────────────────────────────────────────────┐
  │   Aspect    │ Grade │                      Notes                       │
  ├─────────────┼───────┼──────────────────────────────────────────────────┤
  │ Correctness │ A     │ Matches SpEC algorithm; test validates output    │
  ├─────────────┼───────┼──────────────────────────────────────────────────┤
  │ Testing     │ A-    │ Good coverage, but missing small n_ph edge cases │
  ├─────────────┼───────┼──────────────────────────────────────────────────┤
  │ Readability │ A     │ Clear variable names and comments                │
  ├─────────────┼───────┼──────────────────────────────────────────────────┤
  │ Style       │ A     │ Follows project conventions                      │
  ├─────────────┼───────┼──────────────────────────────────────────────────┤
  │ Performance │ A     │ O(n_ph log n_ph) triangulation; acceptable       │
  └─────────────┴───────┴──────────────────────────────────────────────────┘

  ---
  Recommendation

  Approve with minor suggestions:

  1. Consider adding a comment to the disk-filling loop explaining why the step-by-2 pattern guarantees
   valid final triangles
  2. (Optional) Add a second test case with smaller n_ph (e.g., 3-4) to verify edge cases
  3. Ensure make doc is run if any header documentation needs updates (not evident from diff)

  The PR is well-executed and addresses a legitimate visualization need. The algorithm is proven (used
  in SpEC) and the implementation is clean with good test coverage.
```

</details>
This is quite similar to Sonnet-4.6. The `code-review` plugin also seemed to use Haiku-4.5 quite a bit, so it may well be that Haiku4.5 is good enough for code review. I expect that when Haiku-4.6 is released it will be good enough for code review, and Sonnet-4.6 with "low effort" should also suffice. In terms of cost, this used about 1% of the session limit and about 0.2% of the weekly limit.

# Interactive rebasing and resolving conflicts

Last Updated: Nils Deppe, March 28, 2026

My (Nils Deppe) experience with this has been extremely bad, even when using Opus 4.6 at the highest level of thinking. In general, for anything that's a slightly bigger rebase, it will get it wrong and make a complete mess of your branch. I have had some success with rebasing, but it so far has been more disastrous and stressful than good. Rebasing and resolving conflicts can be painful, but it seems like the models are not yet good enough to do this with any degree of autonomy and reliability. Currently it seems that simple interactive rebases with no conflicts, or maybe _extremely_ trivial conflicts as commits are reordered Opus 4.6 with max thinking can handle, but anything beyond that seems to fail.