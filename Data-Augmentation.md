We use data_augment.py to augment our dataset. 

Our dataset structure is:
```
  dateset
     |
     sheepa
        |
        ------> images
        |
        ------> labels
        |
     sheepb
        |
        ------> images
        |
        ------> labels
```

# How to use
## Basic data augmentation
`> python --path pathtodataset`

## Advanced
`> python --path pathtodataset --rotate 90 --flip v,h --brightness`



