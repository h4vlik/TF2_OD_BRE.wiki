# Výběr předtrénované neuronové sítě

odkaz: [vyber predtrenovane neurnove site + navod](https://towardsdatascience.com/how-to-choose-the-best-keras-pre-trained-model-for-image-classification-b850ca4428d4)

Použití předtrénované neuronové sítě na svůj dataset ==> TRANSFER LEARNING

text o tranferlearningu: [popis transfer learning ](https://towardsdatascience.com/a-comprehensive-hands-on-guide-to-transfer-learning-with-real-world-applications-in-deep-learning-212bf3b2f27a)

příklad transferlearningu: [tf transfer learning](https://www.tensorflow.org/tutorials/images/transfer_learning)

soubor předtrénovaných neuronových sítí: [github neuronky zoo](https://github.com/onnx/models) nebo [model zoo web](https://modelzoo.co/)

soubor předtrénovaných neuronových sítí: [TF-slim image classification models](https://github.com/tensorflow/models/tree/master/research/slim)

# Kudy dal
- idealni pouzit neuronku natrenovanou na [SVHN dataset](http://ufldl.stanford.edu/housenumbers/) - konkretne format 2
- ulozeny model predtrenovane site + cely kod [tady](https://www.kaggle.com/dimitriosroussis/svhn-classification-with-cnn-keras-96-acc?select=extra_32x32.mat)

# Dalsi ceste
- pouzit sit efficientNet - problem v tom, ze je to trenovano na velky dataset a asi to nebude fungovat uplne dobre.

DULEZITE - transfer training EfficientNet: [postup pro trenink efficitentNet](https://keras.io/examples/vision/image_classification_efficientnet_fine_tuning/)
