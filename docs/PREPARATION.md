# Two-hour presentation preparation

The talk is a one-minute, high-level explanation using the GitHub repository. The homepage follows the speaking order: **Problem → Method → Validation → Takeaway**.

## 120-minute schedule

| Minutes | Activity |
| --- | --- |
| 0–20 | Understand the problem, the two visualization features and the validation result. |
| 20–35 | Run the viewer. Try C for colors, T for the trail, Space for pause and arrows for rotation. |
| 35–55 | Read particle_speed, speed_color and trail_connect in src/visualization.h; locate observe_step and the unchanged SingleStep integrator. |
| 55–80 | Read the English script aloud twice. Aim for 50–60 seconds. |
| 80–100 | Practice the short answers in PRESENTATION.md. |
| 100–115 | Rehearse while scrolling the repository homepage from Problem to Validation. |
| 115–120 | Check the repository link, network, battery and local backup. |

## Essential understanding

- Colors encode instantaneous speed, not individual temperature. Blue is slower and red is faster; the fixed scale saturates at 4.
- The white halo marks atom 0. Its trail contains the most recent 1,000 sampled positions.
- Periodic boundaries connect opposite box faces. Split wrapped paths at crossings to avoid misleading lines through the box.
- In the supplied default case, all 108 final particle states match the original simulation after 3,000 steps, and all 3,001 samples of total energy per particle match.
- The force model, integrator and base viewer are inherited. The additions are visualization, observation and verification, not a new force model or a measured speedup.

## On the day

Open [the presentation section](https://github.com/niujiazhen/csci596-final-md-visualization#presentation). Keep the technical documentation collapsed. Introduce the problem, point to the two same-step comparison images, explain the validation table and end with the takeaway. The public repository can be displayed on the instructor's laptop.

Do not prepare slides or compile the program during the one-minute talk. Record feedback for the final repository submission due December 11. Actual personal rehearsal remains the presenter's responsibility and is not inferred from the prepared files.
