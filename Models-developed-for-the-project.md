Five models were trained to explore the efficiency-speed trade-off. The four EamStcn models use B1 EfficientNetV2 networks for the _key_ and _value_ encoders. The following table details their main differences:

<br/>

<div align=center>

   Model| Module Details | Reason for inclusion
 -- | -- | :--
EamStcn_A   | Residual blocks for the decoder and feature fusion.   Channels in decoder stages: 512, 512, 512 | Maximum accuracy for the best segmentations.
EamStcn_B     | MBConv for the feature fusion and decoder blocks.    Channels in decoder stages: 512, 256, 256 | The most efficient model in terms   of the highest accuracy and lowest parameter count.
EamStcn_C    | MBConv for the feature fusion.   Residual blocks for the decoder.   Channels in decoder stages: 512, 48, 32 | A small, lightweight model with minimal parameters.   The decoder channels are matched to the key encoder stage channels
EamStcn_D   | Residual blocks for the decoder and feature fusion.   Channels in decoder stages: 512, 256, 256 | The same configuration as the   control to compare the EfficientNet encoder backbone with the ResNets
Control   | Residual blocks for the decoder and feature fusion.   Channels in decoder stages: 1024, 512, 512 | ResNet model for comparisons
</div>


