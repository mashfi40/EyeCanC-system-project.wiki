## Dataset
[MRL Eye Dataset](https://mrl.cs.vsb.cz/eyedataset.html): infrared eye images from 37 people.

| Split | Open | Closed | Total |
|---|---|---|---|
| Train (includes validation) | 39,342 | 39,514 | 78,856 |
| Test | 3,610 | 2,432 | 6,042 |

20% of the training folder is used for validation. Some people appear in both train and test.

## Model
- InceptionV3 pretrained on ImageNet, layers frozen
- Flatten, Dense(64, ReLU), Dropout(0.5), Dense(2, softmax)
- Input 80x80x3, classes Closed and Open
- Adam optimizer, categorical cross-entropy, batch size 8, 5 epochs

## Result
Best checkpoint (epoch 1): 92.81% validation accuracy, 0.1789 validation loss. Test results are not recorded in the notebook.

Training code: [model.ipynb](https://github.com/mashfi40/EyeCanC-system-project/blob/main/Eye_data/model.ipynb)
