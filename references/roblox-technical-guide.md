# Roblox Real-Time VFX Technical Guide

This is a design-oriented checklist, not a substitute for current API documentation.

## Useful building blocks
- `ParticleEmitter`: repeated particles with lifetime, size, color, transparency, speed, spread, and related properties.
- `Attachment`: local origin points for emitters, beams, and trails.
- `Beam`: connected visual ribbons between attachments; useful for arcs and energy strands.
- `Trail`: motion history between attachments; useful for slashes and fast-moving objects.
- `MeshPart` / mesh assets: authored silhouettes, rings, shards, cores, and custom forms.
- `TweenService`: controlled transitions for size, transparency, color, and transforms where supported.
- `CFrame`: positioning and orientation for moving effect components.
- `Lighting` and post-processing: scene mood and restrained global accents. Avoid changing global settings for a local effect unless intended.
- `Debris` or explicit cleanup: remove temporary instances.
- Object pooling: consider for frequently spawned reusable effects.

## Choose tools by visual need
Do not use a ParticleEmitter for every shape. Use geometry for authored silhouettes, Beam/Trail for connected motion, particles for small repeated details, and lighting for scene integration.

## Architecture
Separate gameplay logic from presentation:
- Validate ability requests and gameplay outcomes on the server.
- Use client-side presentation for responsive visuals when appropriate.
- Keep damage, hit validation, cooldown authority, and other consequential gameplay rules server-controlled.
- Do not trust client-provided targets, damage, or cooldown claims without server validation.

## Performance
Check:
- Number of active emitters and particles
- Particle overdraw and transparent layers
- Number of temporary instances
- Mesh and texture complexity
- Effect duration and cleanup
- Frequency of spawning
- Lighting/post-processing cost
- Camera distance and screen coverage
- Performance on low-end mobile devices

Use quality tiers when useful. Reduce secondary particles and atmospheric layers before removing the main silhouette or focal point.

## Verification
Consult current official Roblox Creator documentation for exact properties and behavior. Test in Studio and on a representative mobile device when possible. Never invent asset IDs or claim an asset is usable without checking its availability and permissions.
