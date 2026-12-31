# Jetson AGX Orin • Finding small people in 4K video

A Jetson AGX Orin finds people in 4K drone video at 30 FPS and streams the result to a browser. The intended use is search and rescue, where a person can be only 8 to 30 pixels tall. Shrinking the frame would lose them, so the model works at full resolution.

![Live stream frame with people on the beach and in the water marked](images/live-stream.jpg)

*A frame from the live browser stream, scaled down from 4K. The power shown on screen is a momentary reading.*

![Close crop of the same frame with small people marked in the surf](images/small-people.jpg)

*A crop of the same frame with no enlargement. Open the image to see it at full size. In the 4K frame, the people marked here are about 20 to 50 pixels tall.*

## Finding the smallest people

Share of people under 16 pixels tall that were found, at a similar false alarm rate of about 0.6 per frame:

| Model | Found |
| --- | ---: |
| FP16 reference | 72.8% |
| INT8, first attempt | 17.5% |
| INT8, better calibration | 73.8% |
| INT8, better calibration and extra training | 79.6% |

Converting the model to INT8 makes it faster, but the first attempt lost most of the small people. The cause was the calibration step. This group has only about a hundred examples, so differences of a few points should not be generalized.

## Power at 4K and 30 FPS

| Setup | Power |
| --- | ---: |
| Starting point, general-purpose FP16 model | 44.2 W |
| Final version, person-only INT8 model, JetPack 6.2 | 27.27 W |
| Final version, person-only INT8 model, JetPack 7.2.2 | 28.59 W |

Power is the sum of three onboard sensor readings and leaves out the memory supply. All tests used recorded video, not a live camera or a field trial.

---

[Durhasan Yazğan](https://github.com/durhasan02) · Developed together with [Ahmet Güldaş](https://github.com/guldasahmet), who also has [a page on this work](https://github.com/guldasahmet/jetson-4k-demo). Spikedge internship, 2026. Demonstration images and measurements only. The source code remains private.
