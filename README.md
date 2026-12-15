# Forklift Trainer 3D — 0.1R

A mobile-first bilingual learning prototype for a sit-down counterbalance forklift with three hydraulic levers. Not certified training; real control direction and safe operating limits vary by manufacturer, site and attachment. Use the machine manual and qualified practical training.

## Controls
- Steering wheel on left; F/N/R selector, key, parking brake, gas and brake in centre.
- Three spring-return levers on right: Lift (push lower/pull raise), Tilt (push forward/pull backward), Side shift (push left/pull right; example mapping only). Drag vertically and hold; release to return to neutral. Actual side-shift mapping varies.
- Keyboard: W accelerator, S/Space brake, A/D steer, Q/E lower/raise, R/F tilt forward/back, Z/X side shift.
- Camera: driver, chase, overhead.

## Scope
Seven guided exercises: simulated inspection, start, hydraulics, driving, pallet pickup, delivery, parking. Simplified kinematics, collision checks and pallet attachment; not a calibrated dynamics or safety certification model. Three.js loaded from jsDelivr, internet and WebGL required. Realistic models, pedestrian interaction, tipping dynamics, full assessment, progress persistence, and physical device validation are not yet implemented.

## Deployment
Static site, no build step. In GitHub repository Settings > Pages choose Deploy from a branch, main, / (root), Save. Open https://sisyphe2620.github.io/Forklift-Trainer/ after Pages completes. Browser testing is required before treating it as usable.

## Provenance
0.1R is a reconstructed prototype, not a byte-for-byte continuation of the earlier local Alpha archive, whose raw bytes were inaccessible in this session.
