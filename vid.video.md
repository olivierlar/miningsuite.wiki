This operator basically processes **video** files, and displays and performs operations on the successive video frames.

# Accepted input formats

* file name:
Make sure that you include the file extension when specifying the file name.

`vid.video` uses Matlab’s `VideoReader`, which accepts a large range of audio file format. They are listed in [this page](https://se.mathworks.com/help/matlab/ref/videoreader.html)

* `vid.Video` object: for further transformations

* `sig.design` object

# Transformation

* vid.video(..., 'Motion') computes the motion video, by simply computing the difference between successive images.