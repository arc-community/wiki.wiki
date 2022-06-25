# Results of Naïve Approaches / Standard Architectures

## GPT3

Matteo passed training examples of riddles in text form as prompt to GPT3. He reported that GPT was able to solve some riddles, but overall less than 10%.

**Example prompt for an inpainting riddle:**

![matteo_gpt3_input_unknown](https://user-images.githubusercontent.com/9976399/175781479-abc8498c-f0b7-4b50-9c87-1c5d3fb06cf2.png)

**Model response:**

![matteo_gpt3_output_unknown](https://user-images.githubusercontent.com/9976399/175781499-c383d6ce-f99c-43e9-8074-5c8ca432e78e.png)


## ConvNets

andreaskoepf trained simple ResNet like ConvNets from random initialization individually for each of the 800 riddles (see code: [prototyping/naive_net/conv.py](https://github.com/arc-community/arc-research/blob/431d597e2d7e45ce488f74b44beb608299e0678b/prototyping/naive_net/conv.py)). Some riddle test outputs were correctly predicted. The different success rates for training and evaluation set might indicate that the evaluation set contains overall more challenging riddles (less likely to be solved by a simple ConvNet).

Example hyper parameters for a model that solved 26 riddles of the training and 4 of the evaluation set:

```
hparams #11:  {'max_steps': 500, 'lr': 0.0001, 'weight_decay': 0.1, 'num_layers': 2, 'latent_dim': 64, 'hidden_dim': 128, 'dropout': 0.25, 'normalize': 'InstanceNorm', 'nonlinearity': 'LeakyReLU'}
Train: 26/400, (6.500000%)
Eval: 4/400, (1.000000%)
Combined: 30/800, (3.750000%)
Correctly predicted train: ['543a7ed5', '6f8cd79b', 'd364b489', 'a699fb00', '50cb2852', 'bb43febb', 'd90796e8', '54d9e175', '3618c87e', 'b60334d2', '67385a82', '4258a5f9', 'c8f0f002', 'a9f96cdd', 'a79310a0', 'a8d7556c', 'dc433765', 'ce22a75a', 'c0f76784', '32597951', '913fb3ed', 'b1948b0a', '6c434453', 'aedd82e4', 'b6afb2da', '25d8a9c8']
Correctly predicted eval: ['f0df5ff0', 'e0fb7511', '69889d6e', '84f2aca1']
```

It is interesting that ConvNets are capable of solving some riddles given the extremely small amount to training examples.