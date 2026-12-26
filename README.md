# Motion Replicator Demo

Motion Replicator smooths multiplayer movement in Unreal Engine by predicting motion between network updates. This demo shows how to use the component with a character, a moving platform, a physics ball and teleporters.

[Get Motion Replicator on Fab](https://www.fab.com/listings/81b55abe-26e4-4c82-a710-edf16d48ce84) · [Video](https://youtu.be/lS8UVUsT4RU) · [Game Animation Sample](https://www.youtube.com/watch?v=2K7PQVYWFMg) · [Wiki](https://github.com/Dexied/MotionReplicatorDemo/wiki) · [Discord](https://discord.gg/mqV52Qf)

![Motion Replicator](docs/MotionReplicator.jpg)

## Run a multiplayer test

1. Install **Motion Replicator** from Fab for your engine version. This public repository contains the demo only. The project targets **Unreal Engine 5.8** and requires a C++ toolchain to build the demo module.
2. Open `MotionReplicatorDemo.uproject` and rebuild the modules if prompted. The default map is `/Game/ThirdPerson/Maps/ThirdPersonMap`.
3. In the Play menu, set **Number of Players** to **2**, select **Play As Listen Server** and choose **New Editor Window (PIE)**.
4. Move and jump in one window while watching the character in the other. Try the same test with network emulation enabled to see how prediction responds to latency.

## Explore the Blueprints

Open `Content/ThirdPerson/Blueprints` in the Content Browser.

| Blueprint | What to inspect |
| --- | --- |
| `BP_Platform` | Start here for an Actor whose movement comes from the server. |
| `BP_ThirdPersonCharacter` | Compare the character’s motion settings with the platform’s. A locally controlled Pawn sends its snapshots through the server. |
| `BP_BallActor` | Follow **Event Async Physics Tick** to **Call Physics Tick** on the component. |
| `BP_Teleport` and `BP_TeleportedCubeActor` | Find **Request Teleport** and check when it runs relative to the transform change. |

## Add a moving platform

1. Create an Actor Blueprint with a movable root. Enable **Replicates** and disable the Actor’s built-in **Replicate Movement** so only one system updates the remote transform.
2. Add **Motion Replicator Component**. Drive the platform on the server using the Authority output of **Switch Has Authority**.
3. For a vertical lift, select only **Z** in **Send Location Flags**. Clear the other send flags and disable **Send Movement Mode**. Place the platform in the map and test with two players.
4. To reset the lift instantly, set its new location on the server and then call **Request Teleport** on the component. This replaces both prediction snapshots with the new state.

## Tune the motion

| Setting | Default | What to try |
| --- | --- | --- |
| Send Motion Data Interval | 0.05 s | Start at 20 updates per second. Try 0.1 s for 10 updates per second and compare the motion at direction changes. |
| Default Prediction Alpha | 1.0 | Lower it if a platform overshoots when it reverses. |
| Max Ping In Seconds | 0.25 s | Limits the latency contribution to prediction. |
| Min / Max Location Interp Speed | 5 / 10 | Raise these values for faster corrections or lower them for a softer transition. |
| Compress Location | Off | Enable half precision to reduce the position payload. Compare precision at the farthest point in the level. |

For a simulated body, enable **Tick Physics Async** in Project Settings and **Async Physics Tick Enabled** on the Actor. Enable **Apply Location In Physics Tick** and **Apply Rotation In Physics Tick** together. Pass **Delta Time** and **Sim Time** from the Actor’s async physics event into **Call Physics Tick**. The demo already enables async physics in `Config/DefaultEngine.ini`.

For a remote aim offset, read **Get Predicted Control Rotation** from the Pawn’s component. For custom C++ movement, add `MotionReplicator` to your module dependencies and include `MotionReplicatorComponent.h`. Override `GetLinearVelocityToPack_Implementation` and `ApplyLinearVelocityGameThread_Implementation` to connect your own velocity source and receiver.
