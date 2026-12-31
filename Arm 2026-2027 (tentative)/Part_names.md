# Arm 2026-2027 (tentative)

Still in progress: more parts and changes are coming.

Open `Full_Arm_.SLDASM` for the whole arm. Each folder below is one module you can put together on the bench first.

Every file name ends in `_`, so SOLIDWORKS cannot mix these up with the 2025-2026 files. The arm loads nothing from the older folders.

The drawings and cut files in the shop packet use the new names (without the underscore at the end). This list matches them to the old ones.

If the screws cause lag, suppress the `Fasteners` folder in the tree. Each module has its own `Fasteners` folder too. No other part is mated to them, so nothing else moves.

## `A1`

Copy of the real `A1 Draft` assembly. Its four stray lock nuts are switched off and one leftover sketch is hidden.

`Full_Arm_` holds one A1 item, `A1_Module_`. Inside it, `A1_` is used twice so that A1 can turn. `A1_<1>` shows only the parts that stay still on the baseplate (configuration `Fixed_parts`). `A1_<2>` shows only the parts that turn with the arm (configuration `Turning_parts`): the inner shaft, its spacer and preload plate, and the coupler. Together they are one A1. To change A1, edit `A1_` or its parts, not `A1_Module_`. Both halves update by themselves. The `Default` configuration of `A1_` is still the whole A1, the same as before. The links of the gearbox mounting plate inside `A1_` are locked, because using A1 twice made it show a rebuild error. If you change the A1 gearbox or its bearing holder, right-click that plate, choose External References, then Unlock All.

`A1_Old_Plate_` and `A1_Rover_Base_Plate_` came with the draft. They are hidden there and not used in the arm. The arm uses `Baseplate_`.

| New name | Old name |
|---|---|
| `A1_Module_.SLDASM` | new file, holds the two halves of A1 |
| `A1_.SLDASM` | `A1 Assembly Draft.SLDASM` |
| `A1_Bearing_Holder_.SLDASM` | `A1 bearings holder.SLDASM` |
| `A1_Bearing_5972K249_.SLDPRT` | `5972K249_Steel Ball Bearing.SLDPRT` |
| `A1_Motor_EC45_50W_.SLDPRT` | `A1 Motor - Draft.SLDPRT` |
| `A1_Gearbox_GP32_.SLDPRT` | `166174_GP32A-4st.SLDPRT` |
| `A1_Old_Plate_.SLDPRT` | `A1-Plate.SLDPRT` |
| `A1_Moteus_Controller_.SLDPRT` | `Moteus_thing.SLDPRT` |
| `A1_Rover_Base_Plate_.SLDPRT` | `New Arm Base Plate.SLDPRT` |
| `A1_Moteus_Mounting_Plate_.SLDPRT` | `A1 Moteus Mounting Plate.SLDPRT` |
| `A1_Moteus_Holder_.SLDPRT` | `A1 Moteus Holder 2.SLDPRT` |
| `A1_Standoff_93655A244_.SLDPRT` | `93655A244_Male-Female Threaded Hex Standoff.SLDPRT` |
| `A1_Screw_Spacer_.SLDPRT` | `A1 Giga Screw Spacer.SLDPRT` |

## `Baseplate`

The rover plate that A1 bolts to. Dark gray, like L1. Same outline as the 2025-2026 one. The middle hole is now 93 mm instead of 70 mm, and 4 M6 threaded holes on a 104 mm circle hold A1. Behind A1 there are 7 plain M6 holes for a future A1 stop and 6 plain M3 holes for a limit switch. The old small holes that nothing used are gone.

| New name | Old name |
|---|---|
| `Baseplate_.SLDPRT` | `New Arm Base Plate.SLDPRT`, changed |

## `Base`

With both shoulder bearing flanges, the shoulder bearing, and the A2 moteus driver on its spacers. `A1_Base_Plate_` and `A1_Hub_Plate_` have two circles of M6 holes: the inner one (36 mm) fits today's A1, and the outer one (58 mm) is for a wider A1 shaft later.

| New name | Old name |
|---|---|
| `Base_.SLDASM` | new module file |
| `A1_Base_Plate_.SLDPRT` | `A1_Plate_NEW.SLDPRT` |
| `A1_Hub_Plate_.SLDPRT` | `A1_Hub_Plate.SLDPRT` |
| `A1_Rear_Rib_.SLDPRT` | `A1_Rear_Rib.SLDPRT` |
| `A1_Front_Rib_.SLDPRT` | `A1_Front_Rib.SLDPRT` |
| `A1_Side_Plate_Drive_.SLDPRT` | `A1-Side-Plate-Support_i.SLDPRT` |
| `A1_Side_Plate_Bearing_.SLDPRT` | `A1-Side-Plate-Support_LEFT.SLDPRT` |
| `A2_Bearing_Flange_1_.SLDPRT` | `bearing_flange_1.SLDPRT` |
| `A2_Bearing_Flange_2_.SLDPRT` | `bearing_flange_2.SLDPRT` |
| `Moteus_Spacer_8mm_.SLDPRT` | `Moteus_Spacer_8mm.SLDPRT` |

## `A2_Motor_Unit`

With the fixed spacers, the O-ring and the encoder magnet.

| New name | Old name |
|---|---|
| `A2_Shim_Plate_.SLDPRT` | `A2_Shim_2.SLDPRT` |
| `A2_Shim_Ring_.SLDPRT` | `A2_Shim_Ring.SLDPRT` |
| `A2_O_Ring_.SLDPRT` | `A2_O_Ring.SLDPRT` |
| `A2_Gearbox_Spacer_.SLDPRT` | `A2_spacer.SLDPRT` |
| `A2_Encoder_Plate_.SLDPRT` | `encoder_base_plate.SLDPRT` |
| `A2_Encoder_Magnet_.SLDPRT` | `A2_Encoder_Magnet_6x2.5.SLDPRT` |
| `A2_Motor_Unit_.SLDASM` | `A2_motor_unit.SLDASM` |
| `A2_Shaft_Sleeve_.SLDPRT` | `imported_A2-Shim.SLDPRT` |
| `A2_Motor_EC90_220W_.SLDPRT` | `imported_EC90fl-220W-V1.SLDPRT` |
| `A2_Gearbox_CSG20_.SLDASM` | `imported_csg-20-xxx-2uh-lw.SLDASM` |

## `L1`

With the elbow bearing, its two flanges, the stop pads, the shoulder spigot, and the A3 moteus driver on its spacers (`Moteus_Spacer_8mm_` from `Base`). Both side plates have four plain M3 holes next to the stop pads for a limit switch bracket.

| New name | Old name |
|---|---|
| `L1_.SLDASM` | `L1_VECTOR.SLDASM` |
| `L1_Side_Drive_.SLDPRT` | `L1_Side_Drive.SLDPRT` |
| `L1_Side_Bearing_.SLDPRT` | `L1_Side_Support.SLDPRT` |
| `L1_Web_.SLDPRT` | `L1_Web.SLDPRT` |
| `L1_Bulkhead_A2_.SLDPRT` | `L1_Bulkhead_A2.SLDPRT` |
| `L1_Bulkhead_A3_.SLDPRT` | `L1_Bulkhead_A3.SLDPRT` |
| `A3_Stop_Pad_.SLDPRT` | `A3_Stop_Pad.SLDPRT` |
| `A3_Bearing_Flange_1_.SLDPRT` | `bearing_flange_1_A3.SLDPRT` |
| `A3_Bearing_Flange_2_.SLDPRT` | `bearing_flange_2_A3.SLDPRT` |

## `A3_Motor_Unit`

Not finished yet, but it now has its screws. The old one-piece shim is now a plate and a ring, like in the A2 motor unit. The gearbox and gearbox spacer were only turned so their holes line up. Their shape is the same. The cut `O_ring_groove_cleared` in the assembly removes the O-ring that the gearbox maker drew as solid metal, so the black one shows.

| New name | Old name |
|---|---|
| `A3_Shim_Plate_.SLDPRT` | `A3_shim.SLDPRT`, back part |
| `A3_Shim_Ring_.SLDPRT` | `A3_shim.SLDPRT`, front part |
| `A3_O_Ring_.SLDPRT` | new part, black, drawn squashed in the gearbox groove |
| `A3_Gearbox_Spacer_.SLDPRT` | `A3_Spacer.SLDPRT` |
| `A3_Encoder_Plate_.SLDPRT` | `encoder_base_plate_A2.SLDPRT` |
| `A3_Motor_Unit_.SLDASM` | `A3_unit.SLDASM` |
| `A3_Gearbox_CSF17_.SLDASM` | `imported_csf-17-xxx-2uh-ulw.SLDASM` |
| `A3_Old_Harm_Link1_Mount_.SLDPRT` | `imported_A3-Harm-Link1-Intermediate.SLDPRT` |
| `A3_Old_Motor_Harm_Mount_.SLDPRT` | `imported_A3-Motor-Harm-Intermediate.SLDPRT` |

## `A4_Housing`

The uprights, rings and housing tube, with the two A4 bearings inside and the elbow spigot.

| New name | Old name |
|---|---|
| `A4_Housing_.SLDASM` | new module file |
| `A4_Upright_Drive_.SLDPRT` | `A4_Brace_INTEGRATED.SLDPRT` |
| `A4_Upright_Bearing_.SLDPRT` | `A4_Brace_BEARING_SIDE_INTEGRATED.SLDPRT` |
| `A4_Housing_Ring_.SLDPRT` | `cover_brace.SLDPRT` |
| `A4_Housing_Tube_.SLDPRT` | `cover_integrated.SLDPRT` |
| `A4_Bearing_KA025_.SLDASM` | `KA CIRC POC SEPARATOR SAMPLE_02610025.step.SLDASM` |
| `KA025_Cage_.SLDPRT` | `KA CIRC POC SEPARATOR SAMPLE_02610025-0.step.SLDPRT` |
| `KA025_Inner_Race_.SLDPRT` | `KA INNER CATALOG_KA025003.step.SLDPRT` |
| `KA025_Outer_Race_.SLDPRT` | `KA OUTER ANGULAR CONTACT CATALOG_KA025A02.step.SLDPRT` |
| `KA025_Ball_.SLDPRT` | `KA SIZE CATALOG BALL_KA025.step.SLDPRT` |

## `A4_Motor_Unit`

With the motor, gearbox, and the moteus driver on its mount.

| New name | Old name |
|---|---|
| `A4_Motor_Unit_.SLDASM` | new module file |
| `A4_Motor_Holder_.SLDPRT` | `new_motor_holder.SLDPRT` |
| `A4_Motor_EC45_50W_.SLDPRT` | `A56_motor.SLDPRT` |
| `A4_Gearbox_GP32_.SLDPRT` | `A56_gear.SLDPRT` |
| `A4_Moteus_on_Mount_.SLDASM` | `Moteus_assem.SLDASM` |
| `A4_Moteus_Mount_.SLDPRT` | `A4-moteus-mount.SLDPRT` |

## `A4_Shaft_Coupler`

With the A4 flange.

| New name | Old name |
|---|---|
| `A4_Shaft_Coupler_.SLDASM` | new module file |
| `Coupler_1310_.SLDASM` | `shaft_coupler.SLDASM` |
| `Coupler_Hub_1310_.SLDPRT` | `1310-0016-1006.SLDPRT` |
| `A4_Flange_.SLDPRT` | `bearing_clamp_INTEGRATED.SLDPRT` |

## `L2_Tube`

One part.

| New name | Old name |
|---|---|
| `L2_Tube_.SLDPRT` | `new_l2_concept.SLDPRT` |

## `Shared_Parts`

Parts used in more than one module.

| New name | Old name |
|---|---|
| `Bearing_Spigot_.SLDPRT` | `L1_Spigot.SLDPRT` |
| `Thin_Bearing_6656K142_.SLDPRT` | `A4_bearing_new_option.SLDPRT` |
| `Encoder_Standoff_.SLDPRT` | `standoff.SLDPRT` |
| `Encoder_Board_Mount_.SLDPRT` | `shitty_encoder_board_mount_example.SLDPRT` |
| `Encoder_Board_AS5047P_.SLDPRT` | `AS5047P-TS_EK_AB_(ENCODER_BOARD).SLDPRT` |
| `A2_Output_Spacer_.SLDPRT` | `A1_Output_Spacer.SLDPRT` |
| `A3_Output_Spacer_.SLDPRT` | new part, between the A3 gearbox and the drive-side V upright |
| `Moteus_r45_Controller_.SLDPRT` | `20210124-moteus-controller-r45-mechanical (4).step.SLDPRT` |

## `Fasteners`

Every screw, nut and washer. `m3x18_` means an M3 screw 18 mm long under the head. The threads are switched off to cut lag. To see them again, open the fastener and unsuppress its grayed-out features. Only `m5x110_` and `m5_locknut_` in A1 still show threads.

| Name | How many | Where | Old name |
|---|---|---|---|
| `m2.5x10_` | 4 | A2_Motor_Unit: encoder board to its mount | new |
| `m2.5x10_` | 4 | A3_Motor_Unit: encoder board to its mount |  |
| `m2.5x12_` | 4 | A4_Motor_Unit: moteus driver to its mount | new |
| `m2.5x20_` | 4 | Base: moteus driver to the rear rib | new |
| `m2.5x20_` | 4 | L1: A3 moteus driver to the elbow X-brace |  |
| `m2.5_nut_` | 4 | Base: on the m2.5x20 screws | new |
| `m2.5_nut_` | 4 | L1: on the m2.5x20 screws |  |
| `m2.5_nut_` | 4 | A2_Motor_Unit: on the m2.5x10 screws |  |
| `m2.5_nut_` | 4 | A3_Motor_Unit: on the m2.5x10 screws |  |
| `m2.5_nut_` | 4 | A4_Motor_Unit: on the m2.5x12 screws |  |
| `m3x10_` | 6 | Full_Arm: A4 flange to the L2 tube | `m3x10.SLDPRT` |
| `m3x10_` | 8 | A2_Motor_Unit: encoder mount to the encoder plate |  |
| `m3x10_` | 8 | A3_Motor_Unit: encoder mount to the encoder plate |  |
| `m3x12_` | 12 | A4_Housing: uprights to the rings | new |
| `m3x14_` | 10 | L1: elbow bearing flanges | new |
| `m3x18_` | 8 | Full_Arm: A2 motor unit to the Base, bearing side | `m3x18.SLDPRT` |
| `m3x18_` | 16 | Full_Arm: V upright and A3 output spacer to the A3 gearbox output |  |
| `m3x22_` | 6 | L1: shoulder spigot | new |
| `m3x25_` | 6 | A4_Housing: elbow spigot | new |
| `m3x25_` | 10 | Full_Arm: L1 to the A3 motor unit |  |
| `m3x35_` | 10 | A3_Motor_Unit: gearbox spacer, gearbox and shim ring to the shim plate | new |
| `m3x40_` | 6 | A4_Housing: front ring to the tube | new |
| `m3x50_` | 7 | A2_Motor_Unit: encoder plate to the shim plate, through the standoffs | `m3x50.SLDPRT` |
| `m3x50_` | 7 | A3_Motor_Unit: encoder plate to the shim plate, through the standoffs |  |
| `m3x55_` | 6 | Full_Arm: A4 motor unit to the A4 housing | `m3_screw_long.SLDPRT` |
| `m3_nut_` | 6 | Full_Arm: on the m3x55 screws | `M3 nut.SLDPRT` |
| `m3_nut_` | 8 | A2_Motor_Unit: on the m3x10 screws |  |
| `m3_nut_` | 8 | A3_Motor_Unit: on the m3x10 screws |  |
| `m3_nut_` | 16 | L1: on all 16 screws |  |
| `m3_nut_` | 12 | A4_Housing: on the m3x40 and m3x25 screws |  |
| `m3_washer_` | 6 | Full_Arm: on the m3x55 screws | `m3_washer.SLDPRT` |
| `m3_washer_` | 8 | A2_Motor_Unit: on the m3x10 screws |  |
| `m3_washer_` | 8 | A3_Motor_Unit: on the m3x10 screws |  |
| `m3_washer_` | 16 | L1: on all 16 screws |  |
| `m3_washer_` | 12 | A4_Housing: on the m3x40 and m3x25 screws |  |
| `m4x14_` | 2 | A4_Shaft_Coupler: clamp screws in the coupler hub | `2800-0004-0014_90128A207.SLDPRT` |
| `m4x16_` | 4 | A4_Shaft_Coupler: A4 flange to the coupler hub | new |
| `m5x8_low_head_` | 3 | A2_Motor_Unit: motor to the shim plate | `M5x8_low_head.SLDPRT` |
| `m5x8_low_head_` | 3 | A3_Motor_Unit: motor to the shim plate |  |
| `m5x40_` | 8 | A2_Motor_Unit: gearbox spacer to the shim plate | `m5x40.SLDPRT` |
| `m5x40_low_head_` | 8 | Full_Arm: A2 motor unit to the Base, drive side | `low_profile_m5.SLDPRT` |
| `m5x110_` | 4 | A1: long A1 screws | `91290A134_Black-Oxide Alloy Steel Socket Head Screw.SLDPRT` |
| `m5_locknut_` | 4 | A1: on the m5x110 screws | `90576A104_Medium-Strength Steel Nylon-Insert Locknut.SLDPRT` |
| `m6x20_` | 4 | Full_Arm: Base to the A1 shaft | new |
| `m6x22_` | 8 | Full_Arm: L1 to the A2 gearbox output | new |
| `m6x25_flat_head_` | 4 | Full_Arm: A1 outer ring to the baseplate | new |
