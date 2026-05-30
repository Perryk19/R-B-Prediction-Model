# R-B-Prediction-Model
Python code that takes a song and determines if it will likely chart based on musical features.

**Why?** I discovered an R&B artist who opened at my first solo concert. After listening to his music on repeat, I wondered why I had not heard of him sooner. 
He has an old soul and his use of instrumentals intrigued me. His raspy voice intrigued me. It got me to thinking if there was a way to determine if his music is
chart worthy. In my opinion, he most definitley is, but I wanted to see if I could prove it statistically. I wondered if there was correlation between music features
and success on charts, so I tested it.

**How does it work?** I used a Spotify and Billboard charts data set from Kaggle to test this theory. I first began by combining the data sets and filtering by the R&B
genre. I checked for any missing dat and began to organize and clean. I took out any unnecessary columns and began to get an idea of what was included in the data. 
I looked at the the artist frequency to determine if there would be any bias in my results. I displayed the averages of weeks on board, peak rank, and popularity
for all artists. I then displayed the correlations between popularity and musical features, peak rank and musical features, and weeks on board and musical features.
This showed me that there was in fact correlation and some had shown stronger correlations. 

**Any future plans?** I am working on furthering this project to become a prediction model that allows a user to input a song and its musical features and
determine if the song would have a chance at charting. My thought is to have this available for up and coming artists to determing if there song would likely chart 
or record labels could use it to decide if they wanted to sign an artist. 
