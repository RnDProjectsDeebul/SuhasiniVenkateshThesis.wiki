## Topic: Combined Speaker Diarization and Recognition with Attention-based Segmentation [Not finalized yet]

Speaker diarization and speaker recognition are two important speech-processing technologies with complementary strengths that can be combined to enable powerful new applications. Speaker diarization aims to segment an audio recording into homogeneous segments according to the identity of the speaker, while speaker recognition aims to verify or identify the identity of a speaker from their voice. Individually, these technologies have limitations that can be addressed by combining them.

**Speaker diarization**

Speaker diarization, also known as speaker segmentation or speaker clustering, refers to the process of partitioning an input audio stream into homogeneous segments according to the identity of the speaker. The goal is to answer the question “who spoke when” without having any prior knowledge about the speakers.

![image](https://github.com/RnDProjectsDeebul/SuhasiniVenkateshThesis/assets/62026329/9a26096b-bb43-4586-bd9f-b751a07a99ac)

Traditional speaker diarization systems have typically been comprised of numerous independent sub-modules, each serving a specific purpose in the overall process, as illustrated in the below figure

![image](https://github.com/RnDProjectsDeebul/SuhasiniVenkateshThesis/assets/62026329/0617ebf1-47ca-44ff-90c7-8babb240e7dc)

1. Voice Activity Detection (VAD): This module of speaker diarization is responsible for distinguishing speech segments from non-speech parts in audio recordings, facilitating the removal of unwanted sections such as silences and other non-speech sounds.

2. Segmentation: This step involves extracting small segments of audio continuously such that each segment usually contains only one speaker.

3. Speaker embedding: This module is responsible for creating speaker embeddings of the segmented audio chunks, which are a fixed-size vector representation of the audio clipping.

4. Clustering: This module clusters similar embeddings and assigns generic labels to them.

In the final step of speaker diarization, we generate Rich Transcription Time-Marked (RTTM) files, which provide a comprehensive summary of the speaker segmentation and labeling information obtained through the speech segmentation and clustering stages.

A key advantage of speaker diarization is the lack of need for labeled training data from enrolled speakers. Systems can be developed in an unsupervised fashion by optimizing clustering performance on unlabeled audio. This allows speaker diarization to be applied to audio containing previously unseen speakers. However, the lack of speaker labels also means speaker identities cannot be determined. Diarization provides anonymous labels like “Speaker 1” without indicating who that speaker actually is.

**Speaker Recognition**

Speaker recognition refers to identifying or verifying the identity of speakers from their voices. Speaker identification determines which registered speaker provides a given speech sample from a set of known speakers.

![image](https://github.com/RnDProjectsDeebul/SuhasiniVenkateshThesis/assets/62026329/3d9c32e5-4f53-44d3-bc12-aa626e0953c8)

Modern speaker recognition systems extract speaker embeddings using neural network models trained on large labeled datasets. During enrollment, reference embeddings are stored for each known speaker. At test time, embeddings are extracted from an input sample and compared to the references to identify speakers or verify claimed identities.

Unlike speaker diarization, speaker recognition requires extensive labeled training data with multiple samples per enrolled speaker. However, a key advantage is that recognized speaker identities correspond to real names and profiles.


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