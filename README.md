# Meena: a prenatal health monitoring app

**A design for helping pregnant women track contractions and urine tests at home, and share the results with a doctor**

![Animation of the Meena app design: sign up, profile, weekly view, contraction kit, urine strip and doctor list](assets/app_walkthrough.gif)

Regular check-ups can catch problems such as preeclampsia and preterm labor early, but many women in Bangladesh can't visit a clinic often. Meena combines two home kits with a phone app, so a doctor could follow a pregnancy from a distance.

> [!WARNING]
> This is a student concept from 2021, not a medical device. It hasn't been tested on patients and must not be used for medical decisions.

📄 **[Full report](docs/Meena_Report.pdf)** · 🎬 **[Demonstration video](https://drive.google.com/file/d/181gUBDEMz58IHIHHx7jw6MJlwbkMgj6l/view)** · 💻 **[Notebooks](notebooks)**

## Project status

| Part | Status in 2021 |
|---|---|
| 📱 Phone app | Screens designed |
| 🤰 Contraction kit | Hardware designed, prototype in development |
| 🧠 Term or preterm model | First training experiment (see [results](#results)) |
| 🧪 Urine test reader | Method designed, software not built |

## Contraction monitoring

![Block diagram: electrodes, AD8233, Arduino, Bluetooth module and battery, sending data to a phone and cloud server](assets/contraction_kit.png)

A patch on the lower abdomen would measure the electrical activity of the uterus, called an electrohysterogram (EHG).

1. Electrodes pick up the signal, and an AD8233 chip amplifies it.
2. An Arduino Nano reads it and sends it to the phone by Bluetooth.
3. A neural network on a server looks for signs of preterm birth.
4. The app shows the result and can alert the family or doctor.

### Data

The model uses the [Term-Preterm EHG Database](https://physionet.org/content/tpehgdb/1.0.1/) from PhysioNet: 300 recordings, 262 from full-term and 38 from preterm pregnancies. Each lasts 30 minutes.

<img src="assets/signal_channels.png" width="420" alt="3D plot of the 12 signal channels in one recording">

*The 12 signal channels from one recording*

### Model

A small 1D convolutional network with 268,609 parameters:

| Stage | Layers |
|---|---|
| Features | 6 convolution layers with max pooling and batch normalization |
| Summary | Global average pooling |
| Decision | Dense layers of 128, 32 and 1 units, with a sigmoid output |

Training used the Adam optimizer with a learning rate of 0.0001 for 100 epochs.

## Urine testing

<img src="assets/urinalysis_method.png" width="560" alt="Flowchart: photograph the strip, separate the color boxes, match each color to its label and produce a chart">

The user would photograph a dipstick on a color board. The app would then compare each colored square with the reference colors and estimate values such as protein and glucose. It needs only simple image processing, not a neural network.

## Results

| Saved training run | Accuracy |
|---|---:|
| Training | 86.87% |
| Validation | 88.33% |
| Always answering "term" on the same validation data | 88.33% |

**This doesn't show that the model can detect preterm birth.** Its validation accuracy matches a model that always answers "term". The training notebook also loads the same recording for every row, so the network never saw the differences between patients. The class-balancing step wasn't used in this run.

The experiment needs to be repeated with every recording loaded and with patients kept separate between training and testing.

## Notebooks

| Notebook | Purpose |
|---|---|
| [1_data_exploration](notebooks/1_data_exploration.ipynb) | Looks at the recordings, channels and patient details |
| [2_class_balancing](notebooks/2_class_balancing.ipynb) | Creates extra samples to balance term and preterm |
| [3_model_training](notebooks/3_model_training.ipynb) | Builds and trains the network |

They were written for Google Colab in 2021, with older versions of Python and Keras. To run them, download the dataset and change the file paths to your own Google Drive.

## Team Meena

Shams Nafisa Ali, Tasnim Nishat Islam and Fariza Siddiqua

Bangladesh University of Engineering and Technology (BUET), 2021

## Data citation

> G. Fele-Žorž, G. Kavšek, Ž. Novak-Antolič and F. Jager, "A comparison of various linear and non-linear signal processing techniques to separate uterine EMG records of term and pre-term delivery groups," *Medical & Biological Engineering & Computing*, 46(9):911–922, 2008.
