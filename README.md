# WHATIF

WHATIF is a Ren'Py visual novel about a new student's first day at college. Small choices shape Monty's confidence, friendships, and the way he sees the day.

## Run from source

1. Install the Ren'Py 8 SDK from [renpy.org](https://www.renpy.org/).
2. Clone or download this repository.
3. Open the Ren'Py Launcher, add this project folder if it is not listed, select **What Happens**, and click **Launch Project**.

The project source is in `game/`. The quiz is in `game/quiz.rpy`; story flow and screens are in `game/script.rpy` and `game/screens.rpy`.

## Build the Windows submission

1. Open the project in the Ren'Py Launcher.
2. Select **Build Distributions**.
3. Select the Windows distribution and start the build.
4. Zip the complete Windows distribution folder produced by Ren'Py. Include the executable and every supporting file in that folder; do not submit only the `.exe`.
5. Upload that ZIP as the Windows game package and provide this source repository as the GitHub repository.

The build has not been generated yet. Run the game and Ren'Py's lint check before creating the final package.

## Dependencies, AI, and backend

- Requires the Ren'Py 8 runtime. A built Windows distribution includes the runtime needed to launch the game.
- No server, network service, or backend is used.
- No AI model is included or called. Typed replies are classified locally by a deterministic keyword and response-length helper in `game/script.rpy`.
- Quiz questions and response lines are authored in `game/quiz.rpy`; they do not require an external model.
- `game/libs/` contains no third-party packages.
- The sunset scene looks for an optional licensed audio file at `game/audio/binary_sunset.ogg`. If it is absent, the game skips the music cue without failing.

## Demo video

A gameplay video is required for submission. See [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md) for a suggested recording outline. Record the game itself after building and checking it; a script or screenshot is not a substitute for the video.

## Submission status

- [x] Ren'Py source project and local setup instructions documented.
- [x] Runtime dependencies, AI/model use, and backend status documented.
- [ ] Run the project and Ren'Py lint check.
- [ ] Build and inspect the Windows distribution.
- [ ] Record and review the gameplay demonstration video.
- [ ] Create/push the GitHub repository and add its URL to the submission.
- [ ] Confirm the final package and video open on a second Windows machine, ideally an Intel AI PC.
