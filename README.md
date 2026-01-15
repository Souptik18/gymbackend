# Gym Backend – Recommendation System

This repository contains a **FastAPI-based backend** for a personalized gym recommendation system deployed on **Render**.

## Overview
The system provides workout and training plan recommendations using **machine learning similarity techniques** based on user Health fitness data and preferences.

## Tech Stack
- **Backend:** FastAPI (Python)
- **ML Algorithms:** Cosine Similarity, K-Means Clustering
- **Deployment:** Render

## Features
- User segmentation using **K-Means clustering** based on fitness goals and activity levels  
- Personalized recommendations generated using **cosine similarity** on user feature vectors  
- RESTful APIs for real-time recommendation delivery  
- Scalable and production-ready backend architecture  

## Recommendation Logic
- User health and preference data is converted into feature vectors  
- K-Means clusters users into similar fitness groups  
- Cosine similarity ranks workouts and plans within clusters  

## Deployment
The backend is deployed on **Render** for continuous availability and scalability.

## Use Case
Designed to support fitness applications requiring **data-driven, personalized workout recommendations**.




