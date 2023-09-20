## Topic: Combined Speaker Diarization and Recognition with Attention-based Segmentation [Not finalized yet]

Speaker diarization and speaker recognition are two important speech-processing technologies with complementary strengths that can be combined to enable powerful new applications. Speaker diarization aims to segment an audio recording into homogeneous segments according to the identity of the speaker, while speaker recognition aims to verify or identify the identity of a speaker from their voice. Individually, these technologies have limitations that can be addressed by combining them.

**Speaker diarization**

Speaker diarization, also known as speaker segmentation or speaker clustering, refers to the process of partitioning an input audio stream into homogeneous segments according to the identity of the speaker. The goal is to answer the question “who spoke when” without having any prior knowledge about the speakers.

![image](https://github.com/RnDProjectsDeebul/SuhasiniVenkateshThesis/assets/62026329/0617ebf1-47ca-44ff-90c7-8babb240e7dc)


This research focuses on combining speaker diarization with speaker recognition, such that the final output not only contains the speech boundaries of individual speakers but also the actual speaker name. 

The main idea of this research are two folds:
1. Employ attention-based speaker segmentation, eliminate the traditional clustering module of the speaker diarization task, and then directly replace it with the speaker recognition module. 
2. Implement a transformer-based few-shot learning for speaker recognition such that the model is capable of learning with limited audio data for each speaker.

### Workpackage

**R1** Create a dataset for combined speaker diarization and speaker recognition

**R2** Implement a transformer-based speaker change detection module and train on the simulated dataset

**R3** Implement a transformer-based few-shot recognition and train on the VoxCeleb dataset

**R4** Inference of speaker-recognized diarization by sequentially combining the above modules

**R5** Evaluate the combined speaker diarization and recognition

---------------------------------------------------------------------------------------------------------------------

### Sprint Goals

---------------------------------------------------------------------------------------------------------------------

#### September 15th 2023

1. ![100%](https://progress-bar.dev/100) Finalize the model architectures to be used for both speaker change detection and speaker recognition modules
2. ![90%](https://progress-bar.dev/90) Write a Project Proposal with a suitable title 
3. ![0%](https://progress-bar.dev/0) Meet up with professors and get the final approval
4. ![100%](https://progress-bar.dev/100) Create a dataset of at least 25hours for a combined speaker diarization task and recognition task with manual annotation (Using YouTube Audio)
5. ![100%](https://progress-bar.dev/100) Implement speech mixture algorithm for diarization dataset simulation
6. ![100%](https://progress-bar.dev/100) Generate a simulated dataset for the speaker diarization task using the VoxCeleb dataset

---------------------------------------------------------------------------------------------------------------------

#### October 15th 2023

1. ![0%](https://progress-bar.dev/0) Submit the thesis proposal
2. ![0%](https://progress-bar.dev/0) Create a dataset of at least 25hours for a combined speaker diarization task and recognition task with manual annotation (Using YouTube Audio)
3. ![0%](https://progress-bar.dev/0) Implement transformer-based few-shot recognition and train on the VoxCeleb dataset
4. ![0%](https://progress-bar.dev/0) Write the dataset chapter for the final thesis report.