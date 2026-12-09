Instagram Creator Clustering Using Hierarchical Clustering
📌 Project Overview

Instagram Creator Clustering is a Machine Learning project that aims to group Instagram content creators based on their social media performance, audience size, engagement, and content activity using Hierarchical Clustering.

The project uses unsupervised machine learning to identify creators with similar characteristics and categorize them into different groups. This helps understand creator behaviour, identify potential influencers, and support data-driven influencer marketing strategies.

🎯 Objectives
Analyse Instagram creator performance and engagement.
Group creators based on similar characteristics.
Identify high-performing and low-performing creators.
Understand audience engagement patterns.
Discover potential influencers.
Visualize creator segments using clustering techniques.
🧠 Algorithm Used
Hierarchical Clustering

Hierarchical Clustering is an unsupervised machine learning algorithm that groups similar data points into a hierarchy of clusters.

This project uses Agglomerative Hierarchical Clustering, a bottom-up approach in which:

Each creator initially forms an individual cluster.
The algorithm calculates distances between clusters.
The closest clusters are merged.
This process continues until the desired cluster structure is obtained.
A dendrogram is used to visualize the hierarchical relationships.
Distance Measurement

Euclidean distance can be used to measure the similarity between Instagram creators.

Linkage Method

Ward linkage can be used to minimize the variance within merged clusters.

📊 Dataset Description

The dataset contains Instagram creator-related information.

Possible features include:

Feature	Description
Creator_ID	Unique creator identification
Followers	Total number of followers
Following	Number of accounts followed
Posts	Total posts uploaded
Likes	Average likes received
Comments	Average comments received
Engagement
