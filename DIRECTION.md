# Tumble Lab development plan

Let a learner reproduce tunneling and see exactly when the solver resolves contact.

**Design reference** · [Box2D](https://box2d.org/documentation/index.html)

These are proposed milestones. Each stage includes a check that demonstrates the result.

## Next · Collision gallery

Show discrete and continuous motion side by side for a fast circle and a thin obstacle.

**Acceptance check** · Check time of impact against an analytic fixture. Clearly label unsupported shape pairs.

## Then · Solver diagnostics

Plot contact impulses, penetration depth and energy drift while changing the timestep.

**Acceptance check** · Compare seeded stacks across three timesteps and export the measurements for headless regression tests.

[Back to the README](README.md)
