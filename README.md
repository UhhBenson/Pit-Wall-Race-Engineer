<img src="PIT-WALL-Banner.png" width="100%" alt="PIT / WALL Race Engineer">

# <img src="PIT-WALL-Profile.png" width="44" height="44" align="absmiddle" alt=""> PIT / WALL Race Engineer 2.0

**Free for Windows x64 · Le Mans Ultimate and F1 25 · Local voice recognition**

[**Download v2.0 for Windows**](https://github.com/UhhBenson/Pit-Wall-Race-Engineer/releases/download/v2.0/PitWall-2.0-Setup.exe) · [Release notes](https://github.com/UhhBenson/Pit-Wall-Race-Engineer/releases/tag/v2.0) · [Setup](#get-on-track) · [Radio commands](#talk-to-chris) · [Roadmap](ROADMAP.md)

Ask Chris where you’ll catch slower traffic, how long your tyres will last or where you lost time on your last lap. **Version 2.0 brings Le Mans Ultimate to PIT / WALL**, with the same Race Desk, radio controls and session review tools you use in F1 25.

[![LMU live timing demo at Portimão. An LMP2 is projected to catch GT3 traffic at Turn 10.](images/v2/traffic.png)](images/v2/traffic.png)

*Le Mans Ultimate demo · Portimão · LMP2*<br>
The orange marker shows where you’re likely to catch traffic. Filter the map by class, follow your car or collapse the driver list for a clearer view. Select any screenshot to enlarge it.

## Get on track

**First install** — [Download the installer](https://github.com/UhhBenson/Pit-Wall-Race-Engineer/releases/download/v2.0/PitWall-2.0-Setup.exe) (1.51 GB). Allow 4.1 GB of free space. Windows may show an unknown publisher warning because the installer is unsigned. The package includes Chris’s recorded voice, local speech recognition models and circuit data.

**Updating from v1.9** — Finish your session, stop recording and back up your profile in **Settings → Setup & data**. Choose **Settings → Check for updates → Update and restart**. Leave your existing installation in place. The new voice runtime requires a full download.

1. Pick your headset and microphone in the setup wizard. In **Demo**, hold **F9**, say “Radio check” and release.
2. Switch to **Live** and enter a driving session. PIT / WALL detects the game and reads its telemetry.
3. Check that your lap and position update. Select **Record** to save a session and **Stop recording** before leaving it.

| Game | Connection on the same PC | What to try first |
| --- | --- | --- |
| **Le Mans Ultimate** | Enter a session to connect through local shared memory. | Drive LMGT3, LMP2 or Hypercar. Watch class traffic and check whether fuel or virtual energy limits your stint. |
| **F1 25** | Enable UDP telemetry, choose the 2025 format and use `127.0.0.1` on port `20777`. | Compare practice laps, follow qualifying gaps and estimate your race rejoin position. |

## Inside the car

| Race Desk · LMGT3 | Damage · Hypercar |
| --- | --- |
| [![Four tyre temperatures, pressures and wear readings in the LMGT3 demo](images/v2/tyres.png)](images/v2/tyres.png) | [![Hypercar contact zones and wheel condition in the Le Mans demo](images/v2/damage.png)](images/v2/damage.png) |
| Read all four tyres at once or select a wheel to ask Chris about it. | Check contact zones and wheel condition. The car diagram changes with your class. |

*Both screens show simulated sessions. Available readings depend on the game and car.*

## Plan an endurance stint

[![Hypercar strategy demo comparing fuel range, virtual energy and mandatory stops](images/v2/strategy.png)](images/v2/strategy.png)

*Le Mans Ultimate demo · Le Mans · Hypercar*<br>
Here, fuel could last 7.5 laps, but virtual energy limits the stint to 5.7. Chris uses the shorter range to estimate the pit window. Check the event’s mandatory stops and enter the required and credited counts where shown.

- **Multiclass traffic** — See where you might reach a slower group, how close the next braking zone is and whether a straight offers a better opportunity.
- **Pit strategy** — Compare stopping now with extending the stint. Assess tyre wear, rival stops, weather and likely traffic after rejoining where the game provides those readings.
- **Team radio** — Spotter and safety calls take priority. Chris can resume interrupted advice when it’s still relevant.

## Talk to Chris

Enable hands-free listening and start with “Chris,” or assign push-to-talk to a wheel or button box in **Settings**. Try these questions while driving.

| Start with | Follow up with |
| --- | --- |
| “Chris, tyre temperatures.” | “What about the fronts?” |
| “Chris, who’s ahead of me?” | “Am I catching him?” |
| “Chris, who’s in P10?” | “Compare P10 and P15.” |
| “Chris, when should we pit?” | “Why then?” |

For a missed call, open **Session Review → Review tools → Voice diagnostics**. Choose **Inspect next calls** before repeating the question. **Save stats** exports timings and status without the words you spoke. Try a practice session before hiding your HUD in VR. Some details still require the display.

## Find time between runs

| F1 25 · Shanghai | Le Mans Ultimate · Circuit of the Americas |
| --- | --- |
| [![Driver Intelligence showing corner deltas and a personalised Shanghai practice plan](images/v2/shanghai.png)](images/v2/shanghai.png) | [![LMGT3 corner review comparing braking and throttle pickup on two COTA laps](images/v2/cota.png)](images/v2/cota.png) |
| **Driver Intelligence** highlights recurring losses. Ask “Chris, give me a personal drill” to focus your next run. | **Session Review** compares braking and throttle pickup by corner. Look for a pattern before changing the setup. |

*Replay examples from recorded sessions. The COTA comparison uses player telemetry.*

- **Lap Coach** compares your braking and throttle pickup with reference laps. Some circuit layouts need a driven lap before an outline appears.
- **Setup Lab** helps you test a change in practice and compare similar laps before deciding whether to keep it.
- **Recording and replay** let you review LMU field positions or F1 telemetry. Say “Save that incident” to mark a moment for review. LMU field recordings include driver names.

Press **Ctrl + K** to find a tool. Use **Pop out** in Pit Wall, Setup Lab or Session Review to move a panel to a second monitor.

## Your data and support

Recognition and radio playback run on your PC without a paid voice account. Update checks connect to GitHub. Manage local data, weekend logs and update preferences under **Privacy & Data**. Use **Settings → Setup & data** to back up or restore your profile or rerun the wizard.

When reporting a problem, include your version, game, car class, circuit and what happened. Review diagnostics for personal information before sharing. The [v2.0 release notes](https://github.com/UhhBenson/Pit-Wall-Race-Engineer/releases/tag/v2.0) explain replay coverage and remaining live headset and multiclass validation.

[Privacy policy](PRIVACY.md) · [Consumer agreement](CONSUMER-AGREEMENT.md) · [Project roadmap](ROADMAP.md) · [All releases](https://github.com/UhhBenson/Pit-Wall-Race-Engineer/releases)

PIT / WALL Race Engineer is an independent companion unaffiliated with the games’ developers, publishers and licensors.
