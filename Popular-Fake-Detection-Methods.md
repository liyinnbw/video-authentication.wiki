## Fake Categories
- Inter-frame
  - Insert/Remove frames (play speed change may fall under this category)
    - Insert
      - Frames from the same video (duplication)
      - Frames from different videos (splice)
    - Remove
- Intra-frame
  - Copy-paste (means insert/remove objects in video)
    - Insert
      - green screen composing
      - face swap
    - Remove (inpainting)
      - Temporal copy and paste (use other frames to fill the hole)
      - Exemplar-based texture synthesis (use same frame adjacent pixels to fill the hole)
      - Seam carving?
      - deep-learning-based inpainting [source1](https://www.youtube.com/watch?v=RtThGNTvkjY) [source2](https://www.youtube.com/watch?v=BKdxR9bQQMU) [source3](https://www.youtube.com/watch?v=tgiWGdr1SnE)
  - Upscale-crop
  - Deep frame generation?

## Passive Detection Methods Comparison
|ID|Method|Paper|Assumptions|Compression Tolerance|Detected Fakes|Localisation|Notes|Possible Adversarial Attack|
|---|---|---|---|---|---|---|---|---|
|1*|Correlation & Frequency phase-based approach|2007 [Exposing Digital Forgeries in Video by Detecting Duplication](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.86.7023&rep=rep1&type=pdf)<br>2013 [Local tampering detection in video sequences](http://home.deib.polimi.it/bestagini/_Papers/2013_MMSP_video_tampering.pdf)|Duplicated frame has high spacial-temporal correlation (ambiguous if scene is static). Duplicated pixel block can be detected in frequency space (ambiguous if camera can move)|Not sure|Inter-frame duplicate or intra-frame duplicate|Frame & Pixel|Ambiguous if the scene is static or camera moves, need to estimate camera motion to remove ambiguity|Use a different video's content|
|2*|Noise-based approach|2006 [Detection of Forgery in Digital Video](https://www.academia.edu/360301/Detection_of_Forgery_In_Digital_Video)<br>2008 [Video Forgery Detection Using Correlation of Noise Residue](https://www.researchgate.net/publication/221273886_Video_forgery_detection_using_correlation_of_noise_residue#:~:text=We%20propose%20a%20new%20approach,as%20a%20feature%20for%20classification.) |Inserted frame from different source deviates a lot from mean frame noise. Intra-frame forged region has different noise pattern with the rest of the frame.|No|Inter-frame insert or intra-frame copy-paste|Frame & Pixel|Hard threshold or use bayesian classifier|Compress video a lot to destroy original noise pattern|
|3|Noise & quantisation residue-based approach |2011 [Blind Video Tamper Detection Based on Fusion of Source Features](https://ieeexplore.ieee.org/document/6128728)|Use both noise and other features that could be altered by video tampering|Yes|Inter-frame insert or Intra-frame copy-paste|Frame & Pixel|More robust to compression than just using noise feature|Compress video a lot to destroy original noise pattern|
|4|Spatial-temporal pixel coherence-based approach|2014 [A passive approach for effective detection and localization of region-level video forgery with spatio-temporal coherence analysis](https://www.sciencedirect.com/science/article/abs/pii/S1742287614000310)|If camera dosen't move, removed intra-frame object causes spatial-temporal pixel inconsistencies|Not sure|Intra-frame object removal|Frame & pixel|Need camera motion estimate if camera moves|Use video that has camera movement hard to estimate|
|5|Accumulative difference image (ADI)-based approach|2009 [Exposing digital video forgery by ghost shadow artifact](https://dl-acm-org.libproxy1.nus.edu.sg/doi/pdf/10.1145/1631081.1631093)|Assume camera don't move, ADI of inpainted video looks different from normal video ADI|Yes|Intra-frame inpainting|Frame & pixel|Camera cannot move|Use video that has camera movement hard to estimate, compression to destroy original noise pattern, consider non-inpainting fakes|
|6|Optical flow -based approach|2014 [Identifying video forgery process using optical flow](https://link-springer-com.libproxy1.nus.edu.sg/chapter/10.1007%2F978-3-662-43886-2_18)<br>2015 [Detection of regional copy/ move forgery in MPEG videos using optical flow](http://ee.sharif.edu/~bidokhti/files/Bidokhti_aisp2015.pdf)|Anomalies in optical flow suggest inter-frame fakes. Assume uncompressed CCTV footage. Assume camera don't move|Not sure|Inter-frame insert/delete/duplicate|Frame|Assumption may not hold|Compress faked video|
|7*|Non-RGB color space-based approach|2018 [Detection of deep network generated images using disparities in color components artifacts in non-RGB color space](https://arxiv.org/pdf/1808.07276.pdf)|If neural-net was used in fake, artifacts may appear in non-RGB color space because neural-net only learn to generate valid RGB colors|Not sure|Intra-frame copy-paste|Frame & pixel|Though the paper was about deepfaked faces, it can be applied to general deep-learning-based forgery. Some non-RGB color spaces includes: HSV,YCbCr,YUV,LUV,CMYK,HLS,LAB|Inter-frame fakes, intra-frame upscale crop|
|8|Cross-correlation based approach|2018 [Detection of deepfake video manipulation photo response non uniformity (PRNU) analysis](https://www.researchgate.net/publication/329814168_Detection_of_Deepfake_Video_Manipulation)|Assume cross-correlation of PRNU is consistent for untampered videos|Not sure|Intra-frame copy-paste|Can't localize|The paper used PRNU, but cross-correlation can be applied to other features too|Camera move, inter-frame fakes, intra-frame upscale crop|
|9|Edge-blur-based approach|2020 [Effective and fast deepfake detection method based on Haar wavelet transform blur inconsistencies](https://ieeexplore.ieee.org/abstract/document/9142077)|Assume pasted content has blurry edges, which are inconsistent with the rest of the video frame|Not sure, does compression introduce blur?|Intra-frame copy-paste|Frame & pixel|The paper was about detecting faked face, but blur can occur in other faked video also. However, you need to know which region to search first.|Inter-frame fakes, blur original video before copy-paste faked content|
|10|Frequency space-based approach|2020 [Preliminary Forensics Analysis of DeepFake Images detection using fourier transformation](https://arxiv.org/pdf/2004.12626.pdf)|Weird pattern can appear in fourier space (after some enhancement)|Not sure|deepfake|Intra-frame|The paper showed result with deepfake, not sure if general copy-paste fake show similar artefacts|Inter-frame fake, non-face fake, compression|
|11|Error level analysis-based approach|(fotoforensics)[https://fotoforensics.com/tutorial-ela.php]|Similar edges should have similar brightness, similar texture should have similar coloring, flat surface should have similar coloring|Not sure|Intra-frame|Frame & pixel|Popular image forensic method|Compression, inter-frame, similar lighting/sharpness content swap|

## Dataset
- 2012 [SULFA](http://sulfa.cs.surrey.ac.uk/index.php)
- [Video Trace Library](http://trace.eas.asu.edu/) not sure how to use
- 2020 [Deep Fake Detection Challenge (DFDC)](https://arxiv.org/pdf/2006.07397.pdf) Facebook's dataset, the largest deepfake dataset so far

## Existing Fake Detection Software
- [VideoCleaner](http://videocleaner.com/download.html) 
  - [Intra-frame copy-paste detected due to lack of noise](https://youtu.be/WBz3TJeuKdQ?t=453)
- [Amped Authenticate](https://ampedsoftware.com/authenticate)
  - Leading forensic image authentication software
  - Can analyse image in different color spaces, error-level analysis, pixel correlations, duplicate copy-paste

## References
- [Video containers & codecs](http://write.flossmanuals.net/a-look-at-open-video/understanding-codecs-and-containers/)
- 2015 [Detection of video forgery: A review of literature](https://www.researchgate.net/publication/281940622_Detection_of_video_forgery_A_review_of_literature)
- 2017 [Video content authentication techniques: a comprehensive survey](https://link.springer.com/content/pdf/10.1007/s00530-017-0538-9.pdf)
- 2020 [A Comprehensive Analysis on Video Forgery Detection Techniques](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3563382)