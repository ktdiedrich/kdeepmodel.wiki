# Kdeepmodel
Deep learning model training and inference 

## Author 

Karl Diedrich, PhD <ktdiedrich@gmail.com>

## Environment 

Runs on [k-ai-dev](https://github.com/ktdiedrich/k-ai-dev)

## Presentations
* [Training lung segmentation](https://docs.google.com/presentation/d/e/2PACX-1vQSvZJ0TZHqibV-8PlY0Ngg90jZW10V2sJIMZ_rjGgjchbcoVPm7XTW1yH9-EWx3vf2f-3htZk5sV-d/pub?start=false&loop=false&delayms=3000&slide=id.p)
* [Tiny Machine Learning for Microcontrollers](https://docs.google.com/presentation/d/e/2PACX-1vTCgNnUNgwlHQlB115kDbCP_ikViM6WuqErsd3f1heB7p6uN8ZC46VtFvUha44BR7aSijOUBAH3BxH1/pub?start=false&loop=false&delayms=3000&slide=id.p)
* [Deep Learning Pipeline from Data to Deployment](https://docs.google.com/presentation/d/e/2PACX-1vShoT9S6oBCyyZJQSwXRYAP_men8sSrA6uil4BfBw-0x76EN9t2O3kcIC6xyuORb7nXgOWi769JMYWV/pub?start=false&loop=false&delayms=3000&slide=id.p)

## [Deep Learning on Internet of Things (IoT)](https://github.com/ktdiedrich/deepIoT/wiki)

## Scripts and example usage 

### Image segmentation 

#### Train segmentation model 

train_resnet_segmentation.py

train_resnet_segmentation.py -i  .../lung-xray/CXR_pngs -M  .../lung-xray/masks -o  .../output/lung-xray/models/

train_resnet_segmentation.py -i  .../lung-xray/MontgomerySet/CXR_png -M  .../lung-xray/MontgomerySet/ManualMask/bothMask/ -o  .../output/lung-xray/models/Montgomery

train_resnet_segmentation.py -i  .../lung-xray/ChinaSet_AllFiles/CXR_png -M  .../lung-xray/ChinaSet_AllFiles/mask -o  .../output/lung-xray/models/China


#### predict segmentation and save Torchscript 

segment_image.py  .../lung-xray/CXR_pngs/MCUCXR_0041_0.png  .../output/lung-xray/models/weights_2020.05.17.pt --output_dir  .../output/lung-xray/predictions -s  .../output/lung-xray/models/weights_2020.05.17.ts.zip

segment_image.py  .../lung-xray/CXR_pngs/CHNCXR_0647_1.png  .../output/lung-xray/models/China/weights_2020.05.17.pt --output_dir  .../output/lung-xray/predictions -s  .../output/lung-xray/models/China/weights_2020.05.17.ts.zip

