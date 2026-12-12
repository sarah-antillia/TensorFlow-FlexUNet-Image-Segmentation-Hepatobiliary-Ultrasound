<h2>TensorFlow-FlexUNet-Image-Segmentation-Hepatobiliary-Ultrasound (2026/12/12)</h2>
Toshiyuki Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Hepatobiliary-Ultrasound</b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a 384x384-pixel cropped PNG 
<a href="https://drive.google.com/file/d/1gtmU41YPL32a4zgOPMY6ilcwQC5qUhui/view?usp=sharing">
<b>LUS-7Seg-ImageMask-Dataset.zip
</b>
</a> (<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>)
which was derived by us from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/mdnazmushsayeedanik/lus-7seg-dataset">
LUS-7Seg_Dataset
</a> by Md. Nazmush Sayeed Anik .
<br><br>
<hr>
<b>Actual Image Segmentation for LUS-7Seg Images of 384x384 pixels</b><br>
As shown below, the inferred masks resemble the ground-truth masks except for the first case. <br>
<br>
<b>class_color_map={Liver: white, Gallbladder: green}</b><br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/10169_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/10169_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/10169_1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/10709_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/10709_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/10709_1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/11033_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/11033_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/11033_3.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<h3>1. Dataset Citation</h3>
The dataset used here was derived from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/mdnazmushsayeedanik/lus-7seg-dataset">
LUS-7Seg_Dataset
</a> by Md. Nazmush Sayeed Anik .
<br><br>
The following explanation was taken from the website above.
<br><br>
LUS-7Seg is a multi-annotation dataset designed for multi-class standard plane classification and anatomical segmentation in hepatobiliary ultrasound. It contains 10,507 high-quality 2D images from 2,415 healthy subjects, covering 7 core hepatobiliary standard planes. Crucially, each image is equipped with expert-verified, pixel-level masks for the liver parenchyma and gallbladder. This dataset is intended to advance ultrasound computer-aided diagnosis from coarse image-level classification to interpretable, structure-aware localization.
<br><br>
<b>Licenses</b><br>
<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>
<br>
<br>
<h3>
2. LUS-7Seg ImageMask Subset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this LUS-7Seg Segmentation model,
 please download our ImageMaskDataset from the Google Drive:  
 <a href="https://drive.google.com/file/d/1gtmU41YPL32a4zgOPMY6ilcwQC5qUhui/view?usp=sharing">
LUS-7Seg-ImageMask-Subset.zip</a>.
Expand the downloaded and put it under the <b>./dataset</b> folder.
<br>
<pre>
./dataset
└─LUS-7Seg
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>LUS-7Seg Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/LUS-7Seg/LUS-7Seg_Statistics.png" width="384" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is large enough to use for the
 training set of our segmentation model.
<br>
<br>
<<h3>2.2 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the LUS-7Seg TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/LUS-7Seg/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/LUS-7Seg and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 384
image_height   = 384
image_channels = 3
num_classes    = 3
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (3,3)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for LUS-7Seg 3 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
;LUS-7Seg RGB color map dict for 1+2 classes.
;                      Liver: white,     Gallbladder: green
rgb_map = {(0,0,0):0,  (255, 255,255):1, (0, 255, 0):2, }
</pre>
<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 
<!--
As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
-->
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 13,14,15)</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 28,29,30)</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was terminated at epoch 30.<br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/train_console_output_at_epoch30.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/LUS-7Seg/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/LUS-7Seg/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/LUS-7Seg</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for LUS-7Seg.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/evaluate_console_output_at_epoch30.png" width="1024" height="auto">
<br><br>Image-Segmentation-LUS-7Seg

<a href="./projects/TensorFlowFlexUNet/LUS-7Seg/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this LUS-7Seg/test was not low, 
and dice_coef_hybrid was not high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.1367
dice_coef_hybrid,0.878
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/LUS-7Seg</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for LUS-7Seg.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/LUS-7Seg/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for LUS-7Seg Images of 384x384 pixels</b><br>
As shown below, the inferred masks look similar to the ground truth masks.<br>
<br>
<b>class_color_map={Liver: white, Gallbladder: green}</b><br>
<br><br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/10179_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/10179_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/10179_1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/11033_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/11033_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/11033_3.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/11328_0.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/11328_0.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/11328_0.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/11037_0.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/11037_0.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/11037_0.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/11033_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/11033_3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/11033_3.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/images/10957_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test/masks/10957_1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/LUS-7Seg/mini_test_output/10957_1.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. LUS-7Seg: A Multi-Annotation Dataset and Benchmark for Standard Plane Classification <br>
and Anatomical Segmentation in Hepatobiliary Ultrasound 
</b><br>
<a href="https://data.mendeley.com/datasets/cwc37g672d/1">
https://data.mendeley.com/datasets/cwc37g672d/1
</a>
<br><br>
<b>2. TensrFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br><br>
