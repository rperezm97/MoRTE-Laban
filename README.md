# MoRTE-Laban

In work developement of a framework for Motion Representation Translation and Exchange using Labannotation and Laban Movement Analysis. 

Currently supports automatic annotation of Kinect, Mediapipe and Amass data into whole body Labannotation, including legs, jumps, steps, and kicks. 

Requirements are those of Amass, LabanEditor, and Mediapipe. Tested on Python 3.8.

For using the modified laban with amass data, run the modified run_main.bat in MoRTE-Laban/LabanotationSuite/GestureAuthoringTools/LabanEditor.

## AMASS preprocessing

The adapted preprocessing script is located at `scripts/prepare_amass.py`. It retains its original Max Planck Society copyright notice and separate licensing requirements. Obtain the necessary permissions before use or redistribution.

The script writes intermediate and final datasets to `data_output/amass_preprocessed/<experiment_id>/` (ignored by Git). The default experiment ID is `VXX_SVXX_TXX`. Configure the AMASS input path in the script. Its Stage I loop is currently commented out, so the existing workflow assumes Stage I data has already been prepared. The experimental notebook in `notebooks/test.ipynb` uses the same output directory when launched from the notebook directory.

## Licence

See [LICENSE.md](LICENSE.md) for the CC BY-NC-SA 4.0 terms applicable to original project material and the exclusions for third-party code and data.
