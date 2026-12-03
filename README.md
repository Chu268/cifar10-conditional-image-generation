# Class-Conditional Image Generation on CIFAR-10

Generate 32×32 images of specified CIFAR-10 classes and compare model quality using quantitative and visual evaluation.

## Approach

Compared unconditional DCGAN, conditional DCGAN and a VAE, then refined the conditional model. Used Inception features for FID and reviewed samples per class.

## Contribution

I led the group’s generation work: implementing and organising the experiments, evaluating the outputs, selecting the final model and preparing the main notebook. Phyu Sin Lynn reviewed the implementation and results and helped check the conclusions.

## Findings

- Baseline evaluation FID was **47.71** for DCGAN, **55.14** for conditional DCGAN and **204.48** for the VAE. Conditional generation enabled choosing a target class.
- The final conditional model reached **39.05 FID** on the experiment evaluation and **33.69 FID** on the separate CIFAR-10 test run. Compare FID scores within the same evaluation protocol.
- Qualitative review complemented FID by exposing ambiguous and repeated samples.

## Explore the notebook

Open [cifar10-conditional-image-generation.ipynb](./cifar10-conditional-image-generation.ipynb) to read the analysis and see the saved results.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

The notebook downloads CIFAR-10 and the Inception feature extractor through Keras. Training the models is compute intensive.

## Saved visual results

![Output from the project notebook](./result-207.webp)

- [Additional saved figure](./result-213.webp)
