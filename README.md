# MedEquip3D - Ventilator Pack

Interactive 3D mechanical ventilator for learning (React + Vite + Three.js + React Three Fiber).

## Run
    npm install
    npm run dev
Open http://localhost:5173

## Files
- public/models/ventilator.glb      -> the ventilator (open in Blender: File > Import > glTF 2.0)
- public/models/hospital_room.glb  -> hospital room, bed and one patient (scenery)
- src/models/buildVentilator.js  -> code that builds the model from shapes
- npm run export-model           -> re-creates ventilator.glb after you edit buildVentilator.js
- src/data/ventilator.js         -> all learning text (edit freely)

## Replace with your own Blender model
Export from Blender as .glb to public/models/ventilator.glb. Name each part group
exactly like the ids in src/data/ventilator.js (display, alarm, controls, power,
inspiratory, expiratory, humidifier, circuit, testlung, gasinlets, body, trolley).
Name the screen mesh "display_screen" to keep the simulated screen.

All readings are a SIMULATION for education, not real medical data.
