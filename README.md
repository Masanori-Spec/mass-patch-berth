# MassPatchBerth — collision rectangle roster with native mass-property guard

[配布ZIPをダウンロード](./MassPatchBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free offline helper for simple benign 2D game props built from grid-aligned RectangleShape2D children of RigidBody2D. A pile of overlapping collision rectangles can be simplified without changing the union of their occupied area. However, Godot's automatic center-of-mass and moment-of-inertia computation depends on individual shapes and their cached AABBs. Equal collision footprints need not have equal rigid-body dynamics; even the initial rotation can influence the AABB-based distribution.

MassPatchBerth computes an exact minimum disjoint rectangle partition of the unprotected residual grid, preserving every explicitly locked rectangle, and keeps the original if this cannot reduce shape count. It then captures real Godot source/auto-candidate mass properties at specified rest orientations. It retains auto mode when native values match, or sets one captured custom COM/inertia pair when a constant preserves every declared checkpoint. Otherwise the prop is held with no final scene. The free-body impulse and torque response of every final native PackedScene is separately checked.

## Usage

Python 3.10+ standard library for geometry planning, local Godot 4.8 for the real native proof. ReportLab only for rebuilding the visual overview. No network/account or paid service.

    python3 mass_patch.py examples/main.spec.json plan.json
    python3 native_guard.py apply examples/main.spec.json plan.json delivery
    python3 native_guard.py verify-archive examples/main.spec.json plan.json delivery

Fresh names only; no original source edited. The geometry plan alone is not a validated physics derivative. apply returns 0 if every prop is approved at the declared checkpoints, 4 if any prop is HOLD (review folder exists, only approved props have final scenes), 2 for invalid input/stale plan/unexpected native failure (no output folder). Open delivery/project/project.godot in Godot, then scenes/<ID>-source.tscn and scenes/<ID>-final.tscn in the editor. The *-auto.tscn files are provisional diagnostic candidates; never substitute one for a held final. The main project is an isolated proof harness, not a playable demo. CollisionShape2D gizmos can be inspected in the editable scenes. To re-run the native archive, use verify-archive; it validates exact generated script/scene bytes and runs a fresh isolated copy.

All scenes intentionally use collision_layer=1, collision_mask=0, no gravity/damping/sleeping for isolated free-body checks. In a real project, choose appropriate collision layers, masks, dynamics/materials and perform actual contact/stacking/gameplay tests; this program does not validate those. There is no weapon model or attack simulation.

## Specification

Schema mass-patch-1, props 1–6; a prop has unique safe id, integer bounds [xmin,ymin,xmax,ymax] with each coordinate -12..12, positive width/height ≤6 cells, integer unit 4..16 screen pixels/cell, mass 1..20, 1–4 distinct initial angles from 0/45/90/135/180/270 degrees. shapes 1–18 axis-aligned positive integer rects inside bounds, each with a safe distinct ID and lock boolean. Overlap is explicitly allowed in source. Locked rectangles remain in the new roster with identical ID and geometry, even if overlapping other locked rectangles.

Source footprint = union of all closed cell rectangles. Remove the coverage of locked rectangles from the residual. Enumerate all legal disjoint residual rectangles and use first-uncovered-cell subset DP to find the smallest count (lexicographic rectangle order for ties). The target retains all locks and that exact residual partition. If this does not strictly decrease the original count, leave the whole original roster unchanged, including overlap. This deliberately does not solve arbitrary overlapping rectangle-cover minimization or move locked shapes.

Each plan includes exact occupied cells, candidate rectangle and DP counts, minimal disjoint partition, chosen target roster, and nominal center/inertia of source and target. The nominal area-weighted uniform rectangle sum counts overlaps per source rectangle; it is a diagnostic only, not a model of Godot's actual cached broad-phase AABB weights. Geometry preservation is exact for declared grid rectangles, not a statement about solver contacts at internal seams.

## Native mass and free response

For each native generated PackedScene, load a fresh isolated RigidBody2D at each declared initial angle. Wait physics frames, then read PhysicsDirectBodyState2D center_of_mass_local, world-oriented COM offset, inverse_mass and inverse_inertia twice at rest. Require stable measured rest state, and validate inverse mass and local/world COM transform. Use actual direct-space intersect_point at all cell centers within bounds plus one-cell border, validating occupancy and actual loaded rectangle IDs/dimensions. Apply the same benign impulse (2,-3) at world-relative body-origin offset (13,-5) and torque impulse 1.5; no collision interactions, gravity, damping or sleeping. Check native linear/angular velocity against measured mass, COM and inverse inertia, then compare source and final velocity, position and rotation after the same two physics-frame waits.

AUTO candidate retained if all native source states match. Otherwise, if source state is invariant at all declared rest angles, one CUSTOM center of mass and inertia=1/captured inverse inertia are serialized; reopen and re-verify all declared angles. Otherwise HOLD: one constant override cannot preserve all those source checkpoints. This does not determine continuous-pose dynamics. Tolerances: COM component .001 px, inverse mass 1e-7, inverse inertia max(1e-8,1e-5 relative); free velocity/rotation .0001 and position .001. Actual regenerated receipt/scene byte identity is tested in same environment. Native version is recorded in report, alternate builds should re-run apply rather than assuming archived results.

## Results

Main: 3 props, 17→11 collision shapes, exact occupancy. Square 4→1 retains auto mode at 0/90°. Cross 7→5 requires native CUSTOM captured COM (-1.0542777,2.8242619) and inertia 998.0522835 (native units); Step 6→5 requires CUSTOM, 0/90° both pass. At five final rest-angle pairs, reported source/final COM, inverse mass/inertia, linear/angular velocity, position and rotation have max observed difference zero in these fixtures. Cross's area-sum source nominal COM differs from measured native COM; using an ideal lamina instead of measured data would not give the specified native proof.

AngleConflict (4→2 geometry) and Frame (6→5 geometry, overlapping locked rectangles kept) both HOLD because source auto values at 0 and 45° differ while candidate auto also differs. No final scenes for either. A separate actual diagnostic shows a naive constant captured only at 0° for AngleConflict passes 0° but fails 45°: source COM (-2.6573436,11.3566427), zero-only COM (-1.5717449,11.8416786); free angular response -0.0510026254 vs -0.0478021875 rad/s. NoGain 2→2 keeps original (the disjoint partition cannot decrease shape count).

Independent oracle: 450 random + 5 fixtures, 13,286 row-transfer comparisons, 9,892 exhaustive row partition sequences, 2,713 occupied cell checks; 349 props reduced geometrically and 108 no gain, with independent cell-counted nominal moments. Native base suites: 32 measured rest/impulse rows, 1,524 point queries. Calibration extra 13 props (including 6×6 maximum grid), 72 native rows, 2,060 point queries, 9 approved and 4 held. Additional explicit zero-only counterexample not included in aggregate. All examples synthetic benign game-prop geometry.

    bash tests/verify_release.sh /new/absolute/proof-directory

## Primary sources

- [Godot RigidBody2D](https://docs.godotengine.org/en/stable/classes/class_rigidbody2d.html): auto/custom COM and inertia.
- [Godot PhysicsDirectBodyState2D](https://docs.godotengine.org/en/stable/classes/class_physicsdirectbodystate2d.html): direct state, inverse inertia and impulse.
- [Godot RectangleShape2D](https://docs.godotengine.org/en/stable/classes/class_rectangleshape2d.html): collision size.
- [Godot public body implementation](https://raw.githubusercontent.com/godotengine/godot/master/modules/godot_physics_2d/godot_body_2d.cpp): area of cached AABBs used in mass-property update.
- [Godot public collision object implementation](https://raw.githubusercontent.com/godotengine/godot/master/modules/godot_physics_2d/godot_collision_object_2d.cpp) and [header](https://raw.githubusercontent.com/godotengine/godot/master/modules/godot_physics_2d/godot_collision_object_2d.h): transformed/expanded AABB cache. These current-source references explain why not to assume uniform exact rectangle areas; real proof uses installed 4.8 rather than unverified source assumptions.

Scope: Godot 4.8 headless native; generated axis-aligned child rectangles, fixed rest configurations, no arbitrary .tscn parsing, continuous-angle guarantees, joints, external collision response, contacts/friction, actual game scene, GUI, render or other engine versions. Not a performance or physics-accuracy claim; shape count is a maintenance proxy. No publication or paid service. MIT applies to original code/examples; Godot/ReportLab retain own licenses.
