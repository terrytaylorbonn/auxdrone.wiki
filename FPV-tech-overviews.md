I spent a lot of time confused by basic FPV drone concepts. Only to discover that my confusion was because the basic tech concepts were explained rather "sparingly" (if at all) by the experts and product docs (that I found). So on 24.0520 I started writing my own tech concept overviews.

As of 24.0522, the only tech overview I have written is "#5 RC <> RX <> FC" ([7a_technote_#5_tx12_inputs_mixes_outputs_v01_24.0521.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)). I was totally confused by the RC/RX configuration docs. I spent perhaps almost a week on it. Then I finally figured it out. I was confused because of ridiculously complex UI designs, and Youtube expert videos that never explained the basic concepts.  My doc (draft) explains the entire comm chain from the RC buttons/display to the FC.

REFER TO DIAGRAM BELOW.

- Flight 1
  - #1 Frame
  - #2 Battery
  - #3 PC <> FC/ESC. STM, configurator, esc-configurator.
  - #4 FC <> ESC -> motors
  - #5 RC <> RX <> FC ([7a_technote_#5_tx12_inputs_mixes_outputs_.docx](https://drive.google.com/drive/folders/1R1ARg4jw0iTMR_6UeNNsEmrSWqSzS_05)).
  - #8 Modes (basic)
- Flight 2
  - #6 GPS -> FC
  - #7 Camera -> FC -> VTX -> Goggles
  - #8 Modes (advanced)
  - #9 Mission plan
- Flight 3
  - #10 Tuning (logging, mixer, programming (advanced))

![image](https://github.com/terrytaylorbonn/auxdrone/assets/20533814/1f953b2f-73a0-4f7b-a0c2-5385e1b39e28)
