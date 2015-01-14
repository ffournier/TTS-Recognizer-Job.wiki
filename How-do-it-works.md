# Global


![GlobalVision](https://raw.githubusercontent.com/ffournier/TTS-Recognizer-Job/master/GlobalTreatment.png)


# How the service treat the demands ?

The communication between Application and Service.

![AppService](https://raw.githubusercontent.com/ffournier/TTS-Recognizer-Job/master/Global.png)

# Whats a Jobs ?

A Jobs is defined by more job, each job can have other job which call by the service in function of the answer of job.

When a job and his sons are finished, we pass to the next job in the list.

See the graph :
![Jobs](https://raw.githubusercontent.com/ffournier/TTS-Recognizer-Job/master/Jobs.png)

# What a job ?

A job is a class which can treat a job, defines by a message reading and a recognizer vocal with his treatment by answer.

See the graph :

![Job](https://raw.githubusercontent.com/ffournier/TTS-Recognizer-Job/master/Job.png)