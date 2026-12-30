---
layout: page
title: Syllabus
description: Course policies.
---

# Syllabus
{:.no_toc}

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Overview

Safety is a nuanced concept. For embodied systems, like robots, we commonly equate safety with collision-avoidance. But out in the "open world" it can be much more: for example, a safe mobile manipulator should understand when it is not confident about a requested task and understand that areas roped off by caution tape should never be breached. However, designing systems with such a nuanced understanding is an outstanding challenge, especially in the era of large robot behavior models.

In this graduate class, we study how modern artificial intelligence (AI) models (such as vision-language/vision-language-action models, world models, and agents) are changing safety for physical systems operating in the open world. We ask two questions: if (and how) these models can help safety generalize, and what new risks they introduce. From a foundations perspective, we study safety methods from two complementary communities: *control theory* (which enables the computation of safe and robust decisions) and *machine learning* (which enables uncertainty quantification, anomaly detection, and alignment with human preferences). We then turn to frontier questions about these models themselves: how to interpret and steer them, evaluate and stress-test them, secure them against attacks, and reason about catastrophic risk. Throughout the class, there will also be several guest lectures from experts in the field. Students will practice essential research skills including reviewing papers, debating research ideas, writing project proposals, and technical communication.

## Logistics
- **Title**: Embodied Artificial Intelligence Safety, Spring 2027
- **Course Number**: 16-886
- **Lecture**: 11:00AM--12:20PM EST, Mon & Wed
- **Location**: GHC 4215
- **Office Hours**: Please see "Schedule" tab

## Prerequisites
The course is open to graduate students and advanced undergraduates. While there are no strict prerequisites, strong familiarity with sequential decision-making (e.g., optimal control, reinforcement learning, markov decision processes, etc.), machine learning (e.g., supervised learning, deep learning), differential equations, optimization, and probability are highly encouraged. Experience with high-level programming languages like Python and machine learning tools like Pytorch / Tensorflow are also strongly encouraged. 

## Textbooks
There is no need buy any textbook for this course. We will provide lecture notes in this course. The following are companion textbooks that can provide useful further reading: 
* Stuart Russell and Peter Norvig, [Artificial Intelligence: A Modern Approach](https://people.engr.tamu.edu/guni/csce625/slides/AI.pdf)
* Mykel Kochenderfer, Sydney Katz, Anthony Corso, and Robert Moss, [Algorithms for Validation](https://algorithmsbook.com/validation/files/val.pdf) 
* Tamer Basar and Geert Jan Olsder, Dynamic Noncooperative Game Theory, 2nd Edition
* Dimitri Bertsekas, [Reinforcement Learning and Optimal Control](https://eclass.uoa.gr/modules/document/file.php/DI437/Reinforcement_Learning_Bertsekas_Draft.pdf)
* Richard S. Sutton and Andrew G. Barto, [Reinforcement Learning: An Introduction](https://www.andrew.cmu.edu/course/10-703/textbook/BartoSutton.pdf)
* Jorge Nocedal and Stephen J. Wright, [Numerical Optimization](https://www.math.uci.edu/~qnie/Publications/NumericalOptimization.pdf)


## Attendance
Class attendance and participation are key for both your and your peer’s success in this class.
You are expected to attend class in person during the scheduled time, including the final presentations. I understand that occasionally you may have challenges attending (e.g., illness, religious observance, etc.). However, if you anticipate having a challenge regularly attending class, please contact me.

## Academic Integrity
Honesty and transparency are important features of good scholarship. On the flip side, plagiarism and cheating are serious academic offenses with serious consequences. If you are discovered engaging in either behavior in this course, you will earn a failing grade on the assignment in question, and further disciplinary action may be taken.
We encourage you to work together on projects and homework assignments and to make use of
campus resources like Student Academic Success Center (SASC) to assist you in your pursuit of
academic excellence. However, please note that in accord with the university’s policy you must
acknowledge any collaboration or assistance that you receive on work that is to be graded, either
from a person, reference, or a tool (including AI-generation tools like ChatGPT).

## Late Policy
All homeworks and assignments are assigned due dates and should be submitted through the
relevant Canvas portal. If you cannot submit an assignment on time, my default will be to reduce
the grade by 10% for each 24 hour period, up to three days, that the assignment is late. This will
be automatically applied; you do not have to request it. After three days, the assignment will
receive a zero. If you experience an unforseeable emergency and would like me to consider
waiving the late penalty, please email me as early as possible to discuss this request. The 10%
per day deduction does not apply to unexcused late presentations, which will receive a zero
immediately, because they will affect our ability to hold class. Re-scheduling presentations will
be based on schedule availability and the professor’s discretion.

## Accommodations for Students with Disabilities
If you would like to receive accommodation for a documented disability, please first contact
Disability Resources ([access@andrew.cmu.edu](access@andrew.cmu.edu) or 412-268-2013). Let us know as soon as possible so we can discuss reasonable accommodations. If you suspect that you may have a disability
and would benefit from accommodations but are not yet registered with the Office of Disability
Resources, we encourage you to contact them at [access@andrew.cmu.edu](access@andrew.cmu.edu).

## Communication
- **Website**: We will use the class website for posting course content (e.g., lecture notes, paper readings, lecture recordings). 
- **Canvas**: We will use Canvas for uploading all assignments and grades. 
- **Email**: If you email your instructors, please include the substring "[EAIS Course]" to begin a meaningful subject line and have tried to resolve the issue appropriately otherwise. Please use your CMU email account.

## Grading
Grading will be broken down by the following categories:

Percentage | Activity  | 
------|-----|
5% | Participation | 
10%| In-class Quizzes (5 total, but lowest is dropped) |
20%| In-class Exam (1 total) |
10%| Project Proposal |
15%| Midterm Project (Report) |
35%| Final Project (Report + Presentation) |


- **Participation**: We want students to attend lectures in person consistently and participate. The participation grade will come from in-class activities and occassional surveys/polls/Q&A.
- **Quizzes**: At the start of class, we will have a short (5 min) in-class quiz testing conceptual understanding of the material. These quizzes will take place during the first half of the class, during the foundations portion. There will be 5 quizzes in total, but the lowest is dropped.  
<!-- - **Homeworks**: This course will have a few Python implementation-based homeworks that allow you to apply techniques from the class.-->
- **Exam**: We will have one in-person written exam before Spring break and at the half-way point of class. The goal of this exam is to test your understanding of the fundamentals that underly the concepts from the class. 
- **Project**: Students will engage in a semester-long research project related to the themes of the course before presenting them at the end of the semester. The class project can be either an exploration of an original research idea or a thorough literature review (∼ 50 relevant papers, organized so that it identifies gaps in the state of the art).
**You must work in a group of min 2 and max 4 people. Explicit permission from Andrea must be granted if you want to work on an independent project.** To help you make progress throughout the semester, we have three check-points:
	* *Project Proposal:* Early in the semester, students will submit a project proposal / pitch via Canvas. 
	* *Midterm Project:* Midway through the semester, students will submit a mid-term report via Canvas. 
	* *Final Project:* The final project consists of an oral project presentation as well as a final project report of the length of a typical robotics or machine learning conference paper (6 pages).


## Health & Wellness
Take care of yourself. Do your best to maintain a healthy lifestyle this semester by eating well, exercising, avoiding drugs and alcohol, getting enough sleep and taking some time to relax. This will help you achieve your goals and cope with stress.

All of us benefit from support during times of struggle. There are many helpful resources available on campus and an important part of the college experience is learning how to ask for help. Asking for support sooner rather than later is almost always helpful.

If you or anyone you know experiences any academic stress, difficult life events, or feelings like anxiety or depression, we strongly encourage you to seek support. Counseling and Psychological Services (CaPS) is here to help: call 412-268-2922 and visit their website at [http://www.cmu.edu/counseling/](http://www.cmu.edu/counseling/). Consider reaching out to a friend, faculty or family member you trust for help getting connected to the support that can help.

If you or someone you know is feeling suicidal or in danger of self-harm, call someone immediately, day or night:

CaPS: 412-268-2922

Re:solve Crisis Network: 888-796-8226