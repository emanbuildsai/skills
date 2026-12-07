# Run log — [PROJECT NAME]

One row per generation, accepted or not. Rejected runs are the most useful rows. Append only; never edit a past row except to add a verdict.

| Run | Shot | Stage | Model / mode | Settings (res, aspect, duration selected, outputs) | Inputs in upload order | Prompt file | Prompt status | Output file | Measured (duration, res, fps) | Cost | Scores | Verdict | Reason | Changed vs previous | Next single change |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 001 | | still / motion / edit | | | | | AUTHORED / SUBMITTED-EXPORTED | | | | S__/14 or M__/20 | accepted-creative / accepted-delivery / rejected | | | |

Prompt status: `AUTHORED` = text written in chat, the submitted job text was not exported. `SUBMITTED-EXPORTED` = copied from the tool's job record.

## Example rows (from the worked examples)

| Run | Shot | Stage | Model / mode | Settings | Inputs | Prompt status | Measured | Verdict | Reason |
|---|---|---|---|---|---|---|---|---|---|
| AH-M01 | After Hours Shot 01 | motion | not confirmed | not confirmed | selected still v02 | AUTHORED | 5.04 s, 854×480, 24 fps, no audio | rejected | frozen expression, weak wind |
| AH-M03 | After Hours Shot 01 | motion | not confirmed | not confirmed | selected still v02 | AUTHORED | 5.04 s, 854×480, 24 fps; cut at ~3.29 s | accepted-creative | choreography right; rear half ~12 distinct frames/s |
| OMV-S02 | Oakley Scene 02 | motion | Seedance 2.5, References mode | 720p, 16:9, 7 s requested, 1 output | @Image1 opening, @Image2 end composition, @Video1 motion, @Audio1 line | AUTHORED | 5.056 s, 1280×720, 24 fps | accepted-creative | identity, gesture, follow-pan and end arm held |
