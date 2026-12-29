# APEX//01 — Hypercar Experience

A multi-experience React + Vite + Three.js concept website.

## Run locally

1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite (normally http://localhost:5173).
4. For production, run `npm run build` then `npm run preview`.

## Vehicle model

The 3D viewer loads the supplied model locally from `public/hypercar.glb` (`MODEL_URL = '/hypercar.glb'`). The project archive includes the uploaded 3.9 MB model.

## Honest feature boundaries

- The supplied GLB has a dedicated `Paint_Lava` material; Studio paint changes target that material only. Brake options recolor the existing `Caliper_Red` and `Caliper_Yellow` material slots.
- The GLB has four wheel nodes but only one wheel geometry design. The wheel package selector is informational and does not pretend to swap geometry. Brake color changes are applied to existing caliper material slots.
- Engineering exploded mode offsets actual scene nodes. The inspected hierarchy contains a Body node with 52 material primitives, four wheel nodes and a Steering_Wheel node. It does not claim that the body primitives are independent mechanical components.
- Airflow, active aero, performance telemetry, power/torque curves and acceleration are labelled concept simulations, not measured specifications.
- The viewer uses low-cost lighting and capped device pixel ratio. BALANCED, PERFORMANCE and HIGH settings change the React Three Fiber pixel-ratio range and antialiasing behaviour.
- Interface audio is muted by default. Turning it on enables a short synthesized navigation tone; no audio autoplays.

## Environment and rendering

The showroom is lit with local Three.js lights and a dark reflective floor; it does not depend on an external HDRI download. The Studio camera presets ease between front, side, rear, top and orbit positions.

## Model attribution

The bundled vehicle asset metadata identifies “Hypercar” by vinish.dev (https://vinish.dev/free-3d-models/), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Preserve this attribution when redistributing the model.
