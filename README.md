# DetectionP
Этот проект демонстрирует использование OpenCV для обнаружения пешеходов с помощью метода HOG + Linear SVM. Он предназначен для приложений, таких как системы видеонаблюдения и управления движением.

Преимущества
HOG (Histogram of Oriented Gradients): Описание объекта на основе градиентов интенсивности в изображении.
Linear SVM (Support Vector Machine): Модель для классификации объектов.
Требования
Python 3.x
OpenCV 4.5+
Imutils
Установка зависимостей
pip install opencv-python opencv_contrib-python
pip install imutils
Шаги выполнения

Импорт библиотек и инициализация модели:

import cv2
import numpy as np
import imutils

HOGCV = cv2.HOGDescriptor()
HOGCV.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())

Загрузка и предварительная обработка изображения:

frame = cv2.imread("image.jpg")
width = frame.shape[1]
if width > 600:
    frame = imutils.resize(frame, width=600)

Обнаружение пешеходов:

pedestrians, _ = HOGCV.detectMultiScale(frame, winStride=(4, 4), padding=(8, 8), scale=1.03)

Рисование ограничительных рамок:

for x, y, w, h in pedestrians:
    cv2.rectangle(frame, (x, y), (w, h), (0, 0, 100), 2)
cv2.imshow("Output", frame)

Удаление перекрывающихся рамок с помощью non-maxima suppression:

from imutils.object_detection import non_max_suppression
pedestrians = non_max_suppression(pedestrians, overlapThresh=0.5)

Обнаружение в реальном времени:

cap = cv2.VideoCapture("video.mp4")
while True:
    _, frame = cap.read()
    # Обработка кадров видео



 This project demonstrates pedestrian detection using OpenCV with the HOG + Linear SVM model. It's intended for applications like surveillance systems and traffic control.

Key Concepts
HOG (Histogram of Oriented Gradients): Describes objects by analyzing intensity gradients in an image.
Linear SVM (Support Vector Machine): A model for classifying objects.
Requirements
Python 3.x
OpenCV 4.5+
Imutils
Install Dependencies
pip install opencv-python opencv_contrib-python
pip install imutils
Steps to Run

Import Libraries and Initialize Model:

import cv2
import numpy as np
import imutils

HOGCV = cv2.HOGDescriptor()
HOGCV.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())

Load and Preprocess Image:

frame = cv2.imread("image.jpg")
width = frame.shape[1]
if width > 600:
    frame = imutils.resize(frame, width=600)

Detect Pedestrians:

pedestrians, _ = HOGCV.detectMultiScale(frame, winStride=(4, 4), padding=(8, 8), scale=1.03)

Draw Bounding Boxes:

for x, y, w, h in pedestrians:
    cv2.rectangle(frame, (x, y), (w, h), (0, 0, 100), 2)
cv2.imshow("Output", frame)

Remove Overlapping Boxes with Non-Maxima Suppression:

from imutils.object_detection import non_max_suppression
pedestrians = non_max_suppression(pedestrians, overlapThresh=0.5)

Real-Time Detection:

cap = cv2.VideoCapture("video.mp4")
while True:
    _, frame = cap.read()
    # Process video frames
