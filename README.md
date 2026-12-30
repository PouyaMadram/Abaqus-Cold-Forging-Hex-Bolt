

## Results

### Von Mises Stress
<img width="1297" height="727" alt="von_mises" src="https://github.com/user-attachments/assets/48769537-c11b-4cf8-84cc-9248c2821cf3" />

### Equivalent Plastic Strain

<img width="1260" height="728" alt="EquivalentPlasticStrain" src="https://github.com/user-attachments/assets/6acd52e3-53f3-4b23-880d-4b0fdb407bae" />

### Punch Force vs. Displacement

<img width="862" height="537" alt="PunchForcevs Displacement" src="https://github.com/user-attachments/assets/94418360-e63e-407f-8507-cec88fd4c293" />


Total punch force (full bolt). The sharp rise at the end corresponds to die filling.

## Model
- One-sixth (60°) symmetric workpiece with rigid dies and punch
- Friction coefficient: 0.05
- Semi-automatic mass scaling
- Units: mm, tonne, s (stress in MPa)

## How to run
Created with Abaqus 2024. In a new Abaqus/CAE session, use **File > Run Script** and select `HexBolt_ColdForging.jnl` (choose "All files" in the file filter). The script builds the model and submits the job.

Note: the workpiece is a 1/6 sector, so multiply the punch force (RF3) by 6.
