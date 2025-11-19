# SmartPet Classifier

Final project for the Building AI course

## Summary

An AI tool that predicts whether an animal in a photo is a dog or a cat using its height, weight, and body length. Building AI course project.

## Background

Many animal shelters and veterinary clinics struggle to quickly categorize stray animals when records are missing. Misidentification can lead to incorrect care or feeding.  
* Helps shelters process animals faster  
* Reduces human error in visual guessing  
* Personal motivation: I volunteer at a local shelter and see this issue weekly  

## How is it used?

A staff member measures the animal’s height, weight, and length, then enters the values into a mobile app. The AI instantly predicts "dog" or "cat" with a confidence score.  
Used in:  
- Animal rescue centers  
- Veterinary triage  
- Mobile pet health apps  

<img src="https://upload.wikimedia.org/wikipedia/commons/5/5e/Sleeping_cat_on_her_back.jpg" width="300">

## Data sources and AI methods

* **Data**: Synthetic dataset generated from real veterinary statistics (average sizes of common dog/cat breeds)  
* **AI method**: Logistic regression for binary classification (dog=1, cat=0)  
* Future versions could use neural networks with image input  

## Challenges

* Does not work for mixed-breed or rare animals outside training distribution  
* Cannot handle animals with medical conditions affecting size  
* Ethical note: Should never replace veterinary diagnosis—only assist in initial sorting  

## What next?

* Add support for more species (rabbits, ferrets, etc.)  
* Integrate with camera for full image-based classification  
* Partner with real shelters for pilot testing  
* Need help from developers and animal data experts  

## Acknowledgments

* Inspired by the Building AI course by Reaktor and University of Helsinki  
* Example image: [Sleeping Cat on Her Back by Umberto Salvagnin](https://commons.wikimedia.org/wiki/File:Sleeping_cat_on_her_back.jpg) / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
