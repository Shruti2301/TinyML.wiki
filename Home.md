## NOTES ON EDX TINYML

### 1. Explicit Coding
- Defining rules that determine the behaviour of the program.
- Everything is precalculated and predetermined by the programmer.
- Scenarios are limited by complexity.

![image](https://user-images.githubusercontent.com/26565418/99030586-6e8fab80-259b-11eb-972b-197edbcb8857.PNG)

Consider Human Activity Detection, how would we make sure that the man is golfing?
![image](https://user-images.githubusercontent.com/26565418/99030675-a5fe5800-259b-11eb-8cb6-4200ddb6409e.png)

Machine Learning could solve this problem. We can gather lots of sensor data and map them to activity that user is performing.
![image](https://user-images.githubusercontent.com/26565418/99031070-27ee8100-259c-11eb-9edf-dd425fcfddf5.png)

We could use APIs that allow us to find distinguished patterns such as the four bits in every category which makes them apart from one another.

First, the computer will make a guess as to the relationship between the data and its labels.
It does this by randomly initializing a neural network, guesses the relationship between input-labels and measures how good or bad the guess is, which is further optimized for better predictions. We try to minimize the loss with each epoch to obtain high, accurate results. - Learning from Experience

![image](https://user-images.githubusercontent.com/26565418/99031506-4608b100-259d-11eb-95f0-ffc2d722f0a5.png)

We can use square the Euclidean Distance between our guess and the real output(Y) mapped to an input x.

![image](https://user-images.githubusercontent.com/26565418/99032223-05119c00-259f-11eb-815f-54b331690440.png)

Eventually our loss will become zero and our guess = real label. 
[Exploring Loss](https://github.com/Shruti2301/TinyML/blob/gh-pages/ExploringLoss.ipynb)