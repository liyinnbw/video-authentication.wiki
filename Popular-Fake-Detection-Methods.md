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
|Method|Paper|Assumptions|Compression Tolerance|Detected Fakes|Localisation|Notes|
|---|---|---|---|---|---|---|
|Correlation & Frequency phase-based approach|2007 [Exposing Digital Forgeries in Video by Detecting Duplication](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.86.7023&rep=rep1&type=pdf)<br>2013 [Local tampering detection in video sequences](http://home.deib.polimi.it/bestagini/_Papers/2013_MMSP_video_tampering.pdf)|Duplicated frame has high spacial-temporal correlation (ambiguous if scene is static). Duplicated pixel block can be detected in frequency space (ambiguous if camera can move)|Not sure|Inter-frame duplicate or intra-frame duplicate|Frame & Pixel|Ambiguous if the scene is static or camera moves, need to estimate camera motion to remove ambiguity|
|Noise-based approach|2006 [Detection of Forgery in Digital Video](https://www.academia.edu/360301/Detection_of_Forgery_In_Digital_Video)<br>2008 [Video Forgery Detection Using Correlation of Noise Residue](https://www.researchgate.net/publication/221273886_Video_forgery_detection_using_correlation_of_noise_residue#:~:text=We%20propose%20a%20new%20approach,as%20a%20feature%20for%20classification.) |Inserted frame from different source deviates a lot from mean frame noise. Intra-frame forged region has different noise pattern with the rest of the frame.|No|Inter-frame insert or intra-frame copy-paste|Frame & Pixel|Hard threshold or use bayesian classifier|
|Noise & quantisation residue-based approach |2011 [Blind Video Tamper Detection Based on Fusion of Source Features](https://ieeexplore.ieee.org/document/6128728)|Use both noise and other features that could be altered by video tampering|Yes|Inter-frame insert or Intra-frame copy-paste|Frame & Pixel|More robust to compression than just using noise feature|
|Spatial-temporal pixel coherence-based approach|2014 [A passive approach for effective detection and localization of region-level video forgery with spatio-temporal coherence analysis](https://pdf.sciencedirectassets.com/273059/1-s2.0-S1742287614X00046/1-s2.0-S1742287614000310/main.pdf?X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJIMEYCIQCjZq6y5Lq4hbgHwqVY7cGzZtPOpwpr9oOXDDkc3HIuaQIhAJgxVmRhXpHTdpOs1jJ%2BSqaFz4GyaTCGC68l7Ac5BfxqKrQDCG8QAxoMMDU5MDAzNTQ2ODY1Igwx5KabtkpFe%2BEVxccqkQNv4esMN9Vjm8rSUhBEl8eau1FOM0iQidMdPQxoWhZUyhYuYQGGnB9rzasFXpeS2kbAbNTR9TQ%2Fb4XHR3Fb%2Fcs2XHZtGRrzkp6BNOYdcnzDOWNgI3ST6SZFi7xNtxNtc9hRO4ucez6CvFmJjX57%2Ba4GeRRqEzHxSL6lZpXJXwENEmNOmsgTzEC4qIYt%2BMmQaeqM5t9YFIEx7hCPBXZ7qq7S2reKQKTj5hEezFtyMRw1DUrgF0%2BdD%2ByjGRHHSz6bMfrCD8UUnk%2Fv85AGGsKVYQZiNA2%2FwS%2B7lz8Vxi%2FPF5rvE34CHusbosTaY%2FLCwHurFzmI%2FrDmzo%2BoZFOuERg9k62hYunOYdcbcDd%2B%2F9ISuqjgN5jAv5EeHSA81r2S5uYT7n%2BjMhfsQGgbM6ycFT%2FDYUjTLEArnkjk8twWl4Ol6fyfzwR%2FQin7GDqGhwC9g6gJqNnWffrgi5RJHk%2F4Fl%2BXlfmEgeZP04pf9tGg%2FLWpv%2FtLZzQlv4jKqZtgELe2%2Bp842nffWtAKzWPnwGcganuGz4MdTzCY2oL6BTrqAfJG%2F5qqrOHQVULGG5oJO0KGvQjXIt%2BqhRkMk3Li8zMLaG4%2FEZZtB2NaNmwUt9Bs8wpFM%2FLnFlfcHo4JRvOi%2FQoon%2Bqrycwv%2Bhk1DpIuEu9MGf6qmIBxVFnn0rXGGAKbjNYx74rbuM8IOPe8gIRzGUnHKuqWzjYdVyRcu%2FUGO8HoSh3I3Zfa3J2A2twj8Go%2FdZcWl2p%2FmVkz0kfPp0TpkUHo49IqlbTdC9eanlafoTyZlFHfXYm9V%2FkmooJUAS3hc%2BkorIFuPRCNdJw3QY8r3nyRXhXAeoV6qbtYxoJCnnwJOeolAPBVMCdOlA%3D%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20200822T065037Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAQ3PHCVTY3FS36DTE%2F20200822%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=c1c50a2fe1d104a6f783d37f50cb7317d20d90073b90be298ed2b29e1e9546d9&hash=dfb5887153e49ba786750ae05e31fec2eb1e109880a02b0e1b8dcc38d2fdf1b1&host=68042c943591013ac2b2430a89b270f6af2c76d8dfd086a07176afe7c76c2c61&pii=S1742287614000310&tid=spdf-08c23a6b-6691-43f5-a6ca-18cf2a191210&sid=a4c1366635e5344fcb0961c7a6062f8bd0dagxrqa&type=client)|If camera dosen't move, removed intra-frame object causes spatial-temporal pixel inconsistencies|Not sure|Intra-frame object removal|Frame & pixel|Need camera motion estimate if camera moves|
|Accumulative difference image (ADI)-based approach|2009 [Exposing digital video forgery by ghost shadow artifact](https://dl-acm-org.libproxy1.nus.edu.sg/doi/pdf/10.1145/1631081.1631093)|Assume camera don't move, ADI of inpainted video looks different from normal video ADI|Yes|Intra-frame inpainting|Frame & pixel|Camera cannot move|
|Optical flow -based approach|2014 [Identifying video forgery process using optical flow](https://link-springer-com.libproxy1.nus.edu.sg/chapter/10.1007%2F978-3-662-43886-2_18)<br>2015 [Detection of regional copy/ move forgery in MPEG videos using optical flow](http://ee.sharif.edu/~bidokhti/files/Bidokhti_aisp2015.pdf)|Anomalies in optical flow suggest inter-frame fakes. Assume uncompressed CCTV footage. Assume camera don't move|Not sure|Inter-frame insert/delete/duplicate|Frame|Assumption may not hold|
## Dataset
- 2012 [SULFA](http://sulfa.cs.surrey.ac.uk/index.php)
- [Video Trace Library](http://trace.eas.asu.edu/) not sure how to use

## Existing Fake Detection Software
- [VideoCleaner](http://videocleaner.com/download.html) 
  - [Intra-frame copy-paste detected due to lack of noise](https://youtu.be/WBz3TJeuKdQ?t=453)

## References
- [Video containers & codecs](http://write.flossmanuals.net/a-look-at-open-video/understanding-codecs-and-containers/)
- 2015 [Detection of video forgery: A review of literature](https://www.researchgate.net/publication/281940622_Detection_of_video_forgery_A_review_of_literature)
- 2017 [Video content authentication techniques: a comprehensive survey](https://link.springer.com/content/pdf/10.1007/s00530-017-0538-9.pdf)
- 2020 [A Comprehensive Analysis on Video Forgery Detection Techniques](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3563382)