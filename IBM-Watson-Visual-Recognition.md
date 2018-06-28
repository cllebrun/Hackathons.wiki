Visual Recognition is one of the Watson service to quickly and accurately tag, classify and train visual content using machine learning. 

Do you want to start with Visual Recognition ?

You have several options: 

### **1. Use one the pre-trained models: No need to train the service on your pictures !**

* * _General Model:_ Default classification from thousands of classes.
* * _Face Model:_ Facial analysis with age and gender. 
* * _Food Model (beta):_ Whether an image is inappropriate for general use. 
* * _Explicit Model (beta):_ Specifically for images of food items. 
* * _Text Model (private beta):_ Text extraction from natural scene images. 

**Watch the DEMO here:** https://www.ibm.com/watson/services/visual-recognition/demo/#demo

**Look at the full DOC here:** https://console.bluemix.net/docs/services/visual-recognition/getting-started.html#getting-started-tutorial

**APIs reference:** https://www.ibm.com/watson/developercloud/visual-recognition/api/v3/curl.html?curl#introduction

### 2. Train custom models to create specialized classes:
**- DOC:** https://console.bluemix.net/docs/services/visual-recognition/tutorial-custom-classifier.html#creating-a-custom-model

**- TUTO step by step:** https://github.com/fdescollonges/WatsonVisualRecognitionAdvanceWorkshop/blob/master/Lab2%20-%20Create%20custom%20classifier%20with%20UI/Lab2%20-%20Create%20custom%20classifier%20with%20UI.pdf

**- Full TUTO:** https://github.com/fdescollonges/WatsonVisualRecognitionAdvanceWorkshop

![](https://github.com/cllebrun/Hackathons/blob/master/img/vrmodels.png?raw=true)

### 3. Did you know you can also integrate with Apple Core ML?

Visual Recognition now includes support for the Apple Core ML model format. You can use a Core ML version of your Visual Recognition model on your iOS apps.

Start developing: To get started developing with Visual Recognition and Core ML, check out these projects on GitHub:

1. Classify images locally: [Visual Recognition with Core ML External](https://github.com/watson-developer-cloud/visual-recognition-coreml)

1. Integrate IBM Watson™ [Visual Recognition and Discovery with Core ML External](https://github.com/watson-developer-cloud/visual-recognition-with-discovery-coreml)

1. Explore the SDK: [Swift SDK External](https://github.com/watson-developer-cloud/swift-sdk)

