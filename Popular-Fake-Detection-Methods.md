## Fake Categories
- Inter-frame
  - Insert/Remove frames (play speed change may fall under this category)
    - Frames from the same video
    - Frames from different videos
- Intra-frame
  - Copy-paste (means insert/remove objects in video)
    - Insert
      - green screen composing
      - face swap
    - Remove
      - Temporal copy and paste (use other frames to fill the hole)
      - Exemplar-based texture synthesis
  - Upscale-crop
  - Deep frame generation?

## Passive Detection Methods Comparison
|Method|Paper|Assumptions|Compression Tolerance|Detected Fakes|Localisation|Notes|
|---|---|---|---|---|---|---|
|Noise-based approach|2006 [Detection of Forgery in Digital Video](https://www.academia.edu/360301/Detection_of_Forgery_In_Digital_Video)<br>2008 [Video Forgery Detection Using Correlation of Noise Residue](https://www.researchgate.net/publication/221273886_Video_forgery_detection_using_correlation_of_noise_residue#:~:text=We%20propose%20a%20new%20approach,as%20a%20feature%20for%20classification.) |Inserted frame from different source deviates a lot from mean frame noise. Intra-frame forged region has different noise pattern with the rest of the frame.|No|Inter-frame insert or Intra-frame copy-paste|Frame & Pixel|Hard threshold or use bayesian classifier|
|Noise + other features|2011 [Blind Video Tamper Detection Based on Fusion of Source Features](https://ieeexplore.ieee.org/document/6128728)|Use both noise and other features that could be altered by video tampering|Yes|Inter-frame insert or Intra-frame copy-paste|Frame & Pixel|More robust to compression than just using noise feature|

## Dataset
- 2012 [SULFA](http://sulfa.cs.surrey.ac.uk/index.php)
- [Video Trace Library](http://trace.eas.asu.edu/) not sure how to use

## References
- [Video containers & codecs](http://write.flossmanuals.net/a-look-at-open-video/understanding-codecs-and-containers/)
- 2015 [Detection of video forgery: A review of literature](https://www.researchgate.net/publication/281940622_Detection_of_video_forgery_A_review_of_literature)
- 2017 [Video content authentication techniques: a comprehensive survey](https://link.springer.com/content/pdf/10.1007/s00530-017-0538-9.pdf)
- 2020 [A Comprehensive Analysis on Video Forgery Detection Techniques](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3563382)