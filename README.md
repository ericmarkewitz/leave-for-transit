# leave-for-transit
This repo is an application that will alert you when you need to leave the house for your bus

### Plan

My general idea is to create either an iphone app or a webapp where you can put in how far of a walk your bus or train stop is (in mins). The app will then grab the real time location information and calculate how long before you need to leave.

My focus at first will be on the backend and DevOps.

### Data

My plan is to use the Puget Sound One Bus Away data. I'm currently waiting on an API key and will be mocking data until I recieve one.


### Goals

1. Use Terraform to create all cloud resources (backup state in s3)
1. Create a CI/CD Pipeline using GitHub Actions to lint, test, build, create resources, and deploy


### Why

I'm a big fan of public transit, data, and DevOps. Also I want to use this app for my own commute.