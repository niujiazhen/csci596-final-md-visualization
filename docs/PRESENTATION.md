# November 30: one-minute repository presentation

**Course:** CSCI 596 · **Date:** November 30, 2026

Use the GitHub repository itself, as required by the assignment. Show the README and its screenshots; do not switch to slides. Topic approval and signup are complete.

## Spoken script

Hello. My project makes particle motion easier to understand in our molecular dynamics viewer.

The original viewer shows identical colors, so speeds and individual paths are difficult to see.

I added a fixed speed color scale, from blue to red, and a recent path for one highlighted particle. At periodic boundaries, the path is split to avoid false lines across the box.

The screenshots compare both features at the same simulation step.

To check correctness, I compared the extended program with the original simulation. After three thousand steps, all particle positions and velocities match, and the total energy per particle matches at every sampled step.

The result is a clearer visualization without changing the simulated motion.

## Repository navigation

Open [the presentation section](https://github.com/niujiazhen/csci596-final-md-visualization#presentation) before speaking. It skips the file listing. Keep the technical documentation collapsed.

| Time | Show | Say |
| --- | --- | --- |
| 0–16 seconds | **1. Problem** | Introduce yourself and explain the limitation of identical colors. |
| 16–37 seconds | **2. Method**, the two comparison images and three bullets | Point to speed colors, the white halo/trail, then explain periodic gaps. |
| 37–54 seconds | **3. Validation**, two-row results table | Explain the original-reference comparison after 3,000 steps. |
| 54–60 seconds | The bold **Takeaway** immediately below the table | Finish with the clearer-visualization conclusion. |

Only scroll downward. Do not open the technical documentation during the one-minute talk. The main comparison now uses two native screenshots at **step 3000**; the archived three-image technical comparison remains at step 1600.

The 116-word script should take about 56 seconds at 125 words per minute. If necessary, omit “The screenshots compare both features at the same simulation step.” Actual pace should be checked aloud.

## Short answers for questions

| Question | Answer |
| --- | --- |
| What did you add beyond AS07? | Speed colors with a fixed legend, a marked particle's recent trail, periodic segmentation, controls and numerical verification. The base physics and viewer are inherited. |
| What does the color mean? | Instantaneous speed in reduced Lennard-Jones units, from blue at 0 to red at 4 or above; it is not individual temperature. |
| Why a fixed scale? | A given color should mean the same speed across frames. |
| Why does the trajectory have gaps? | A particle crossing one periodic face reappears on the other. Connecting those displayed positions would draw a false long line. |
| Why is the half-box test valid? | Samples are one integration step apart, and the program checks that true per-step displacement is below half a box length on every axis. |
| Why only one particle and 1,000 points? | It keeps the view readable and bounds storage. It shows recent history, not a diffusion measurement. |
| How was correctness checked? | Final positions and velocities of all 108 particles match an independent driver of the original integrator after 3,000 steps. All 3,001 samples of total energy per particle also match. |
| How were the comparison screenshots made? | The two homepage images are native OpenGL captures of step 3,000, with different display settings. The technical documentation shows a separate three-image comparison at step 1,600. |
| Is this faster? | No speedup is claimed. The contribution is visualization and validated observation. |
| What remains before the final deadline? | Submit the final repository URL to Brightspace by December 11. |
