# Abaqus Cold Forging of a Hex Bolt
3D Abaqus/Explicit simulation of cold upset forging of a C10 steel hexagonal-head bolt.

## Results
<img width="1297" height="727" alt="von_mises" src="https://github.com/user-attachments/assets/48769537-c11b-4cf8-84cc-9248c2821cf3" />

## Model
- One-sixth (60°) symmetric workpiece with rigid dies and punch
- Friction coefficient: 0.05
- Semi-automatic mass scaling
- Units: mm, tonne, s (stress in MPa)

## How to run
Created with Abaqus 2024. In a new Abaqus/CAE session, use **File > Run Script** and select `HexBolt_ColdForging.jnl` (choose "All files" in the file filter). The script builds the model and submits the job.

Note: the workpiece is a 1/6 sector, so multiply the punch force (RF3) by 6.
