#  Handwritten Digit Classification using CNN & RNN

##  Overview
This project focuses on building deep learning models to classify handwritten digits (0–9) using the MNIST dataset.  
Two different architectures are implemented and compared:
- Convolutional Neural Network (CNN)
- Recurrent Neural Network (RNN)

The goal is to understand how different neural networks perform on image-based classification tasks.

---

##  Dataset Information
- **Dataset:** MNIST
- **Image Size:** 28 × 28 pixels (grayscale)
- **Classes:** 10 (digits 0–9)

---

##  Models Used

- Convolutional Neural Network (CNN)
-  Recurrent Neural Network (RNN)

---

##  Technologies
- Python 
- PyTorch 

---

##  Results

###  CNN Performance
- Accuracy: ~99.25%
- Very low loss

###  RNN Performance
- Accuracy: ~97%
- Slightly higher loss

---

##  Comparison

CNN performs better because it understands images as 2D structures, capturing spatial relationships between pixels.  
RNN processes the image sequentially (row by row), which leads to loss of spatial context.

---

##  Conclusion

- CNN is the better choice for image classification tasks like MNIST  
- RNN works, but is not ideal for image-based problems  
- This project highlights how architecture choice impacts performance  

---

##  Future Improvements
- Use LSTM/GRU instead of basic RNN
- Test using custom made images
- Deploy model using Streamlit

---
