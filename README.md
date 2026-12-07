# Outfitted

A smart closet that knows what you own, picks what to wear and packs your suitcase. *July 2025 – present · pre-release*

> The source code for this project is private. This repo is the write-up. Landing page: **[getoutfittedapp.com](https://getoutfittedapp.com/)**. More on my site: [ashwinjain.me/projects/outfitted](https://ashwinjain.me/projects/outfitted).

## Why I built it

Getting dressed and packing are the same problem: **knowing what you own and what suits the day**. Outfitted keeps your whole closet on your phone and plans around your **calendar, your trips and the weather**.

I lead a **three-person team** building it, driving the roadmap, feature scoping and design reviews. It's in pre-release: a React Native app on an AWS backend defined in Terraform.

## What I learned

- **Turning a phone photo into a studio-quality product image** (fal.ai / Gemini), then **auto-tagging the garment** by type, color and material with Claude on Amazon Bedrock
- Outfit picks, themed looks for dress codes and full packing lists from **Claude on Amazon Bedrock**, built from your closet, events and Open-Meteo weather
- Architecting the **AWS backend in Terraform** (API Gateway, Lambda, RDS MySQL, S3, Cognito): a **21-table schema** and **40+ Lambda functions** behind 40+ authenticated API routes for closets, trips, events and friends
- **14 reusable Terraform modules** (VPC, RDS, S3, Cognito, API Gateway, Lambda) that now deploy **80 Lambda functions and 100+ API routes** across production and staging
- **Usage caps, spend alarms and a security review** before letting real people in

## Stack

React Native · AWS · Terraform · Amazon Bedrock · Lambda · RDS MySQL · Cognito
