### Assuming the dataset is in the standard format
* Pairs of RGB images in lossless format, 20x20, and metadata(JSON) with scores
* OneDrive folder

### Split the dataset into train and test 
* split JSON metadata, save two JSON files train.json and test.json

### Implement dataset loader
* Return a pair and a score

### Implement model
* Stack two images togther ( 6 x 20 x 20) tensor
* No augmentations 
* Layers  
1. CNN [in=6, out=6, kernel=3]
2. CNN [in=6, out=3, kernel=1]
3. CNN [in=3, out=1, kernel=3]
4. Flatten
5. Linear Layer [..., 1]
6. Sigmoid

Welcome to try other configurations

### Train with MSE loss

### Test Accuracy
1. Run inference on Samsung test
2. Digitize network prediction [0-0.3; 0.3-0.6; 0.6-1]
3. Compute the confusion matrix with Samsung labels

### outcomes
* Code(Nodebook) in the git folder
* Report outcomes in markdown file in appropriate (dataset name) folder in Git
* Include relevant graphs and tables

### Next meeting: Each team member present the progress of training





