# Experiment log

It is already at the root of your repository; fill it in as you go.

**What counts as a step.** One change to the data handling, the network, the
training or the prediction, applied on top of the previous step, with the
reason you expected it to help. Another seed, a rerun or the same change twice
is not a step. An ensemble counts once, however many models are in it.

**What counts as an improvement.** The out-of-fold RMSE of the four
`group_strict` folds (the four `*_val.csv` files pooled, `eval_ok` rows) is
lower than the step before. The leaderboard does not count here.

The signature needs at least four steps that improved, in one chain from the
reference to your selected submission. Steps that did not help stay in the
table, marked "no", and the next step builds on the last one that did.

| # | change | why I expected it to help | config | fold 0 | fold 1 | fold 2 | fold 3 | out-of-fold | kept? |
|---|---|---|---|---|---|---|---|---|---|
| 0 | the reference (my run, RTX 4060, 768 px) | the starting point every step is measured from | `configs/reference.yaml` | 0.1691 | 0.1840 | 0.2299 | 0.1781 | 0.1940 | yes |
| 1 | lr 2e-3 → 1e-3 (at 512 px) | smaller steps should make training less noisy and converge to a better minimum | `configs/lr1e-3.yaml` | 0.1917 | 0.2036 | 0.2376 | 0.1958 | 0.2095 | no |
| 2 | pretrained ResNet-18 (ImageNet), fine-tuned, 512 px (on top of row 0) | the ImageNet filters already detect edges, strokes and sharpness, so the network learns the task better from 1841 photographs than the SmallCNN trained from scratch | `configs/resnet18.yaml` | 0.1423 | 0.1298 | 0.1668 | 0.1418 | 0.1477 | yes |
| 3 | image_size 512 → 768 (on top of row 2) | the label is mostly about fine blur and small type, which shrinking the page to 512 px averages away | `configs/resnet18_768.yaml` | 0.1225 | 0.1291 | 0.1661 | 0.1280 | 0.1394 | yes |
| 4 | head lr 3e-4 → 1e-3, backbone stays at 3e-4 (`lr: 1.0e-3`, `backbone_lr: 0.3`; lab 6 E2, on top of row 3) | the head starts from random weights and needs bigger steps than the pretrained backbone, whose ImageNet filters small steps preserve; at 512 px the course's trial gave 0.141 against 0.148 | `configs/resnet18_768_headlr.yaml` | 0.1296 | 0.1262 | 0.1718 | 0.1363 | 0.1447 | no |
| 5 | freeze the trunk: `freeze: none → trunk`, only layer4 and the head learn (lab 6 E2, on top of row 3, since row 4 did not help) | row 3 overfits: training RMSE falls to about 0.085 while validation stalls around 0.12–0.17 from epoch 9. Keeping conv1–layer3 at their ImageNet weights and BatchNorm statistics leaves fewer weights to fit 1841 photographs with, and the low-level edge and sharpness filters are what the label needs anyway; at 512 px the course's trial gave 0.145 against 0.148 | `configs/resnet18_768_freezetrunk.yaml` | 0.1386 | 0.1277 | 0.1436 | 0.1274 | 0.1348 | yes |
| 6 | backbone ResNet-18 → EfficientNet-B0 (ImageNet), with lab 6's learning rate for it, `lr: 3.0e-4 → 1.0e-3`; trunk frozen and 768 px as in row 5 (lab 6 E3, on top of row 5) | EfficientNet-B0 reached higher ImageNet accuracy than ResNet-18 with fewer weights: its depthwise-separable blocks and squeeze-and-excitation look at finer detail per weight, and fine blur on small type is what the label measures. Its last stages end at 1280 channels against ResNet-18's 512, so the mean/max head sees a richer description of the page; at 768 px the course's trial gave 0.135 against ResNet-18's 0.139 | `configs/efficientnet_b0_768.yaml` | 0.1289 | 0.1312 | 0.1342 | 0.1277 | 0.1305 | yes |
| 7 | backbone EfficientNet-B0 → ConvNeXt-tiny (ImageNet), with lab 6's learning rate for it, `lr: 1.0e-3 → 3.0e-4`; trunk frozen and 768 px as in row 6 (lab 6 E3, on top of row 6) | ConvNeXt-tiny is a modern convolutional network (28 M weights against EfficientNet-B0's 5 M) with clearly higher ImageNet accuracy: its large 7 × 7 depthwise kernels see a wider neighbourhood of each stroke, and LayerNorm instead of BatchNorm makes it indifferent to batch statistics at batch 16. Step 6 showed that a stronger backbone helps even with the trunk frozen, and its tail still learns to read fine blur on small type; at 768 px the course's trial gave 0.121 against EfficientNet-B0's 0.135 | `configs/convnext_tiny_768.yaml` | 0.1404 | 0.1332 | 0.1316 | 0.1220 | 0.1309 | no |
| 8 | augmentation `max_shift: 16 → 32` px (on top of row 6, since row 7 did not help) | row 6 overfits: training RMSE falls to about 0.055 while validation stalls around 0.13 from epoch 7–8. Shifting the page by up to 32 px instead of 16 shows the tail more distinct versions of each of the 1841 photographs, so it has to learn the sharpness of the strokes rather than where on the page they sit. A shift is the safe augmentation of lab 4: unlike blur, brightness or contrast it does not change what the label measures | `configs/efficientnet_b0_768_shift32.yaml` | 0.1287 | 0.1282 | 0.1363 | 0.1228 | 0.1291 | yes |

**Selected submission:** step 8, `submissions/efficientnet_b0_768_shift32.csv` (the four
fold models of `configs/efficientnet_b0_768_shift32.yaml` averaged), public RMSE 0.13856,
checkpoint `models/efficientnet_b0_768_shift32/efficientnet_b0_768_fold{0,1,2,3}_seed42.pt`
(4 × 16346972 bytes, SHA-256 in the README).
