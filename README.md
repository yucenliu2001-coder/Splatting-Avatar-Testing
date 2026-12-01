# SplattingAvatar Unity export

Training output: PeopleSnapshot `male-3-casual`, checkpoint at iteration 30000.

Keep these three files together and preserve their filenames:

- `point_cloud.ply` — trained Gaussian point cloud and appearance attributes.
- `embedding.json` — Gaussian-to-mesh embedding data, including canonical mesh and face/barycentric bindings.
- `embedding.obj` — reference mesh topology used by the embedding data.

The `embedding.obj` topology must match the mesh expected by the Unity importer. Do not substitute another SMPL mesh solely because it has the same vertex count. Confirm coordinate axes, scale, and SMPL shape in the Unity loader before driving it with the badminton motion data.
