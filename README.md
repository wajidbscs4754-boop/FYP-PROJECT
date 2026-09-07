AI-Based Adaptive Personality Assessment (Career Recommendation System)

📌 Project Overview

AI-Based Adaptive Personality Assessment and Career Recommendation System is a proposed web-based software project for the BS in Computer Science, International Islamic University Islamabad (IIUI).

The system is designed to analyze a user's responses to personality-assessment questions using the Big Five (OCEAN) personality model and machine learning techniques. Based on the predicted personality traits, the system will generate visual and explainable personality reports and provide personalized career and skill recommendations.

A key innovation of the proposed system is adaptive questioning: instead of presenting every user with exactly the same questionnaire, the system identifies uncertain or weak personality traits and dynamically selects targeted questions for those traits.

Project status: Final Year Project Proposal / Proposed System

🎯 Objectives

The main objectives of the project are:

Develop a web-based personality assessment system.

Evaluate personality using the Big Five (OCEAN) personality model.

Apply machine learning techniques for intelligent personality prediction.

Generate visual and explainable personality reports.

Recommend suitable careers and skills based on personality traits.

Provide a secure and user-friendly system for users and administrators.

💡 Problem Statement

Many existing personality assessment systems rely on static questionnaires and rule-based scoring. These systems often provide generic results and limited career guidance.

The proposed system aims to improve this process by introducing:

Adaptive questionnaires

Machine-learning-based personality prediction

Personalized personality reports

Career and skill recommendations

Visual explanations of results

Admin analytics and monitoring

🔄 Existing System vs Proposed System

Aspect

Existing Systems

Proposed System

Assessment

Static questionnaires

Adaptive questionnaires based on responses

Scoring

Rule-based / manual

Machine-learning-based prediction

AI Usage

Very limited or none

ML integration for personality prediction

Dataset

Generic / foreign datasets

Localized and user-collected dataset

Learning

No learning or improvement

Model can improve with new data

Personalization

Same result format

Personalized personality reports

Career Guidance

Limited or unavailable

Career & skill recommendation module

Results

Mostly text-based

Graphical and explainable reports

Architecture

Often monolithic

Modular REST API-based architecture

Administration

Limited

Admin dashboard and analytics

Application

Mainly academic/demo

Education, HR, and personal development

🧠 Core Innovation: Adaptive Questioning

Adaptive questioning is the key intelligent component of the proposed system.

Instead of asking every user the same complete set of questions, the system will:

Analyze the user's current responses.

Identify uncertain or weak personality traits.

Select targeted questions related to those traits.

Continue assessment using a tagged question bank.

Use the additional responses to improve the personality prediction.

Adaptive Questioning Flow

User Starts Assessment
        ↓
Initial Questions
        ↓
Analyze Responses
        ↓
Identify Uncertain / Weak Traits
        ↓
Select Targeted Questions
        ↓
Collect Additional Responses
        ↓
Machine Learning Prediction
        ↓
Personality Profile
        ↓
Career & Skill Recommendations

The proposed adaptive mechanism uses:

Rule-based logic

Machine learning models

Confidence-based decision making

A tagged question bank

The intended result is fewer but more relevant questions, improved prediction accuracy, and a more personalized assessment experience.

🧬 Big Five Personality Model (OCEAN)

The system will evaluate personality using the Big Five personality model, commonly represented as:

O — Openness

C — Conscientiousness

E — Extraversion

A — Agreeableness

N — Neuroticism

User responses will be used to estimate these personality traits and generate an understandable personality profile.

🏗️ System Modules

The proposed system contains six major modules:

1. User Authentication & Profile Management

Provides:

User registration

Secure login

User profile management

2. Personality Questionnaire

Provides:

Interactive assessment

Adaptive questioning

Tagged question bank

Response collection

3. AI & Machine Learning Prediction

Processes questionnaire responses and uses machine learning models to predict personality traits.

Potential models specified in the proposal include:

Logistic Regression

Random Forest

4. Personality Analysis & Visualization

Generates:

Personality trait analysis

Visual charts

Graphical reports

Explainable results

Downloadable assessment reports

5. Career Recommendation

Uses personality results to provide:

Suitable career recommendations

Relevant skill recommendations

6. Admin Dashboard & Analytics

Allows administrators to:

Manage users

Manage assessment questions

Monitor system usage

Analyze personality trends

View statistics

👤 User Features

The proposed user-side system includes:

Secure registration and login

Interactive personality assessment

Adaptive questions

Visual personality analysis

Personalized career recommendations

Personalized skill recommendations

Downloadable assessment reports

👨‍💼 Admin Features

The proposed admin system includes:

User management

Assessment-question management

System usage monitoring

Personality trend analysis

Statistical analytics

🛠️ Technology Stack

The proposal specifies the following technologies:

Layer

Technology

Frontend

HTML, CSS, JavaScript, Bootstrap

Backend

Python (Django / Flask)

Database

MySQL / SQLite

Machine Learning

Scikit-learn

Data Processing

Pandas, NumPy

Visualization

Matplotlib / Chart.js

Hardware Requirements

Standard PC or laptop

Internet connection

🔌 Proposed Architecture

The system is planned as a modular, REST API-based web application.

                ┌─────────────────────┐
                │      Frontend       │
                │ HTML/CSS/JS/Bootstrap│
                └──────────┬──────────┘
                           │
                           ↓
                ┌─────────────────────┐
                │       Backend       │
                │   Django / Flask    │
                └──────────┬──────────┘
                           │
          ┌────────────────┼────────────────┐
          ↓                ↓                ↓
   Questionnaire       ML Prediction    User Management
          │                │                │
          ↓                ↓                ↓
   Adaptive Logic     OCEAN Traits       Database
          │                │
          └────────┬───────┘
                   ↓
        ┌──────────────────────┐
        │ Personality Analysis │
        │ & Visualization      │
        └──────────┬───────────┘
                   ↓
        ┌──────────────────────┐
        │ Career & Skill       │
        │ Recommendations      │
        └──────────┬───────────┘
                   ↓
        ┌──────────────────────┐
        │ User Report / Admin  │
        │ Analytics            │
        └──────────────────────┘

📝 Example Assessment Questions

The proposal includes five starting questions for the personality assessment.

Question 1

How do you usually prefer to spend your free time?

Possible responses include:

Reading or learning new things

Socializing with others

Working on personal goals

Relaxing alone

Exploring creative activities

This question supports assessment of Openness and Extraversion.

Question 2

When you are given a task, what do you do first?

Possible responses include:

Plan everything before starting

Start immediately and adjust later

Discuss with others

Work independently

This supports assessment of Conscientiousness and Agreeableness.

Question 3

How do you generally feel in new or unfamiliar situations?

Possible responses include:

Excited and curious

Calm but observant

Slightly nervous

Very uncomfortable

This supports assessment of Neuroticism and Openness.

Question 4

When making important decisions, you rely more on:

Logic and facts

Personal feelings

Advice from others

Past experiences

This supports analysis of decision-making style in relation to the personality assessment.

Question 5

In group activities, you usually:

Take a leadership role

Actively participate

Participate when needed

Prefer to listen quietly

This supports assessment of Extraversion and Agreeableness.

📊 Expected System Output

After completing the assessment, the proposed system will generate:

User Responses
      ↓
Personality Prediction
      ↓
OCEAN Personality Profile
      ↓
Visual Personality Report
      ↓
Career Recommendations
      ↓
Skill Recommendations

The report is intended to be visual and explainable rather than only displaying numerical personality scores.

🎓 Application Areas

The proposed system can be applied in:

Educational Institutions

For student counseling and career guidance.

Career Guidance Centers

For helping individuals understand their personality and possible career paths.

HR & Recruitment

For personality-oriented screening and analysis.

Self-Assessment

For personal development and career exploration.

✅ Benefits

The proposed system aims to provide:

Automated personality analysis

Machine-learning-based predictions

Career-oriented guidance

Personalized assessment

Adaptive questioning

Visual and explainable results

A scalable web-based solution

Administrative analytics

🚫 Out of Scope

The following areas are explicitly outside the proposed project scope:

Clinical or medical psychological diagnosis

Real-time biometric analysis

Facial analysis

Native mobile applications

This project is intended for personality assessment and career guidance, not clinical diagnosis.

📚 References

The proposal references the following sources and technologies:

Goldberg, L. R. (1993). The structure of phenotypic personality traits. American Psychologist.

John, O. P., & Srivastava, S. (1999). The Big Five trait taxonomy.

Scikit-learn Documentation.

Django Official Documentation.

Research articles on personality prediction using machine learning.

👥 Project Team

Team Member 1

Muhammad Ahad Sharafat
BS Computer Science — International Islamic University Islamabad

Team Member 2

Wajid Ali
BS Computer Science — International Islamic University Islamabad

🏫 Academic Information

Degree: Bachelor of Science in Computer Science
Department: Department of Computer Science
University: International Islamic University Islamabad (IIUI)

Project Title:
AI-Based Adaptive Personality Assessment (Career Recommendation System)

Proposal Date: 23 December 2025

📌 Project Vision

The long-term vision of the project is to move beyond static personality questionnaires toward an intelligent assessment system that adapts to each user's responses.

Traditional Assessment
        ↓
Same Questions for Everyone
        ↓
Static Score
        ↓
Generic Result

              VS

Proposed System
        ↓
User Responses
        ↓
Identify Uncertain Traits
        ↓
Adaptive Questions
        ↓
Machine Learning
        ↓
Personalized OCEAN Profile
        ↓
Career & Skill Recommendations

The core idea is to make personality assessment adaptive, personalized, explainable, and useful for career guidance.
