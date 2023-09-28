## 𝒥&ℱ Score When Saving Every Fifth Frame on the DAVIS-17 Validation Dataset (As per all memory models)
<div align='center' width=50>

Model | 𝒥&ℱ(%) | Frames Saved | Nvidia A100 - Frames Per Second
 -- | :--: | :--: | :--:
EamStcn_A   | 83.6 | 403 | 28.3
EamStcn_B     | 82.76 | 403 | 38.1
EamStcn_C    | 80.48 | 403 | 45.8
EamStcn_D   | 83.10 | 403 | 37.8
Control   | 81.52 | 403 | 42.9

</div>

* The results demonstrate an improvement in the 𝒥&ℱ Score of up to 2% when using EfficientNets instead of ResNets(control) for the two encoder networks
* Across the validation dataset, a total of 403 frames are stored in the memory when the segmentation of every fifth frame is automatically saved.
<br/><br/>

## 𝒥&ℱ Score When Using an Adaptive Save Fucntion on the DAVIS-17 Validation Dataset
<div align='center' width=50>

Model| 𝒥&ℱ(%) | Frames Saved | Nvidia A100 - Frames Per Second 
 -- | :--: | :--: | :--:
EamStcn_A  | 84.30 | 383 | 28.6
EamStcn_B     | 83.45 | 380 | 38.5
EamStcn_C    | 80.71 | 372 | 46.4
EamStcn_D   | 83.47 | 382 | 38.2
Control   | 81.68 | 391 | 42.9
</div>

* The adaptive save algorithm improves the 𝒥&ℱ Score (0.2 - 0.7 %) by triggering the save function based on the critical movement in a video sequence
* The adaptive save function reduces the total number of frames stored by about 5%. Fewer frames stored allow for longer videos to be segmented
* Because we only need to encode a frame's value when saving it to memory the inference speed is increased. However, the increase is small because of the cost of calculating the rate of pixel change between frames 
