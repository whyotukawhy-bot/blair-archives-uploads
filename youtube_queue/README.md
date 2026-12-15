# YouTube upload queue

One file per day, named YYYY-MM-DD.json (America/Chicago date). Each file holds the exact parameters for the
Windsor.ai YouTube `upload_video` action: the video is uploaded as private with `publish_at` set to 5:00 PM Central,
and YouTube's own scheduler makes it public then. A daily scheduled task uploads the file for that day
(Windsor's free plan allows one YouTube upload a day). Never set any AI-generated flag.
