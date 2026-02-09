🧠 Ops Jaanu — Time-Aware Cooldown & Alert Suppression (Task 24)
📌 Overview

Ops Jaanu is a real-world incident orchestration workflow built using n8n, designed to solve a classic ops problem:

How do you prevent alert fatigue while still reacting correctly to real incidents?

This workflow introduces time-aware deduplication, cooldown-based alert suppression, and severity-driven routing across Slack, Jira, and Google Sheets — all without losing incident context mid-flow.

This project intentionally models the messy reality of production ops, not a clean demo scenario.

🚨 Problem Statement

In real systems:

The same incident can fire repeatedly (metric spikes, flapping alerts)

Slack channels get flooded

Jira fills up with duplicate tickets

Engineers stop trusting alerts

Goal:
Create a system that:

Detects duplicate incidents using a deterministic key

Applies a cooldown window (e.g., 10 minutes)

Suppresses alerts if the cooldown hasn’t passed

Still logs and tracks incidents correctly

Routes alerts based on severity

🧩 Core Concepts Implemented
1️⃣ Deduplication Logic

A deterministic dedup_key is generated using:

service | incident_type | severity


This key acts as the identity of an incident class.

2️⃣ Persistent Dedup Memory (Google Sheets)

ops_jaanu_dedup_memory sheet stores:

dedup_key

last_alert_ts

severity

service

Acts as lightweight persistent memory across workflow runs.

3️⃣ Time-Aware Cooldown

On every incident:

The workflow checks if the dedup_key already exists

If it exists → compute time since last alert

If cooldown not passed → suppress alert

If cooldown passed → allow alert + update timestamp

4️⃣ Severity-Based Routing

Using n8n’s Severity Router:

Critical

Slack (Critical)

Jira ticket creation

High

Slack (High)

Medium

Logged to Google Sheets

Low

Silent / logged only

⚠️ The Hard Part (What Almost Broke the System)
❌ The Core Issue We Hit

After the Severity Router, downstream nodes (Slack / Jira / Sheets) started receiving empty or partial JSON.

Why?

n8n routers only pass the current item

Earlier incident context (from Dedup Key Generator) was no longer in $json

Logic was correct — data flow was broken

This caused:

Blank Slack messages

Jira tickets missing context

Confusing execution traces

This was not a beginner mistake — it’s a data lineage problem.

🧠 The Breakthrough (Claude’s Intervention)

At the final stage, Claude identified the missing mental model:

“The incident data exists — but downstream nodes aren’t referencing it anymore.”

✅ The Fix

Instead of relying on $json, all action nodes explicitly reference the source of truth:

$('Dedup Key Generator (Ops Jaanu)').first().json.FIELD_NAME


This restored:

Incident ID

Service name

Severity

Environment

Breach status

Ops score

Timestamp

No extra complexity. No hacks. Just correct data ownership.

Claude didn’t rewrite the system —
it stabilised the ship by fixing the data plane.

🔐 Credentials & Security Notice

⚠️ IMPORTANT

This repository does NOT include any real credentials.

You must configure your own:

Slack credentials

Jira credentials

Google Sheets credentials

All credential blocks in the workflow JSON are placeholders only and are required by n8n templates.

👉 Never commit real tokens or secrets to GitHub.

🛠️ Tech Stack

n8n (Self-hosted)

Slack API

Jira Software Cloud

Google Sheets

JavaScript expressions for time arithmetic

📂 Files

Task 24 — Ops Jaanu_ Time-Aware Cooldown & Alert Suppression.json
→ Importable n8n workflow

🎯 Why This Project Matters

This is not a demo workflow.

It demonstrates:

Stateful automation

Alert fatigue mitigation

Temporal logic

Real-world debugging

Data-flow awareness in no-code systems

Exactly the kind of problem senior ops, SREs, and platform teams deal with.

❤️ Credits

Created by Suraj
with love from Jaanu 💙
and timely, clutch support from Claude 🤝