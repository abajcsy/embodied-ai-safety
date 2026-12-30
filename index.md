---
layout: home
title: Home
permalink: /:path/
seo:
  type: Course
  name: Embodied AI Safety 
---

# Embodied Artificial Intelligence Safety 
Spring 2027. 16-886. Monday / Wednesday 11:00-12:20. GHC 4215.

![Image](/assets/images/front-fig2.png)

## Announcements 
<!-- Displays All Annoucements -->
<!-- {% assign announcements = site.announcements | reverse %}
{% for announcement in announcements %}
{{ announcement }}
{% endfor %} -->

<!-- Displays Most Recent Annoucement -->
{% assign announcement = site.announcements | reverse | first %}
{{ announcement }}

## Course Overview 

Safety is a nuanced concept. For embodied systems, like robots, we commonly equate safety with collision-avoidance. But out in the "open world" it can be much more: for example, a safe mobile manipulator should understand when it is not confident about a requested task and understand that areas roped off by caution tape should never be breached. However, designing systems with such a nuanced understanding is an outstanding challenge, especially in the era of large robot behavior models.

In this graduate class, we study how modern artificial intelligence (AI) models (such as vision-language/vision-language-action models, world models, and agents) are changing safety for physical systems operating in the open world. We ask two questions: if (and how) these models can help safety generalize, and what new risks they introduce. From a foundations perspective, we study safety methods from two complementary communities: *control theory* (which enables the computation of safe and robust decisions) and *machine learning* (which enables uncertainty quantification, anomaly detection, and alignment with human preferences). We then turn to frontier questions about these models themselves: how to interpret and steer them, evaluate and stress-test them, secure them against attacks, and reason about catastrophic risk. Throughout the class, there will also be several guest lectures from experts in the field. Students will practice essential research skills including reviewing papers, debating research ideas, writing project proposals, and technical communication.

### Prerequisites
The course is open to graduate students and advanced undergraduates. While there are no strict prerequisites, strong familiarity with sequential decision-making, machine learning, optimization, and probability are highly encouraged. Experience with high-level programming languages like Python are also strongly encouraged.


## Schedule (Tentative) 

{% for module in site.modules %}
{{ module }}
{% endfor %}


## Instructor

<figure style="display: inline-flex;">

<figure>
<img src="/embodied-ai-safety/assets/images/avb.png" alt="Avatar" style="width:200px; height:auto; object-fit: cover; border-radius:50%; padding:20px;">
<figcaption style="text-align: center;"><a href="https://www.cs.cmu.edu/~abajcsy/"><button type="button" name="button" class="btn">Andrea Bajcsy</button>
</a></figcaption>
</figure>

</figure>

## Teaching Assistant(s)

<figure style="display: inline-flex;">

<figure>
<img src="/embodied-ai-safety/assets/images/kn.jpg" alt="Avatar" style="width:200px; height:auto; object-fit: cover; border-radius:50%; padding:20px;">
<figcaption style="text-align: center;"><a href="https://kensukenk.github.io/"><button type="button" name="button" class="btn">Kensuke Nakamura</button>
</a></figcaption>
</figure>

<figure>
<img src="/embodied-ai-safety/assets/images/dg.jpg" alt="Avatar" style="width:200px; height:auto; object-fit: cover; border-radius:50%; padding:20px;">
<figcaption style="text-align: center;"><a href="https://dv-fenix.github.io/"><button type="button" name="button" class="btn">Divyam Goel</button>
</a></figcaption>
</figure>

</figure>


