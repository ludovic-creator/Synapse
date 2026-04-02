# Synapse

Synapse is an AI-powered ESG transaction scoring solution built for the BNP Paribas Graduate Hackathon 2026.

## Overview

The project aims to calculate an ESG score for each payment transaction in near real time using:

- client information
- beneficiary information
- remittance details
- transaction amount

The solution is designed to enrich raw transaction data with ESG insights, explain how each score was derived, and feed dashboard visualizations for business users.

## Main Objectives

- calculate a transaction-level ESG score on a `0-100` scale
- provide a transparent score breakdown and explanation
- detect risk signals from remittance information
- prioritize transactions using exposure based on amount
- power dashboard KPIs such as sector averages, client averages, top 5, and worst 5

## Inputs

- transaction files in CSV or Excel format
- company ESG score repository
- ESG methodology reference documents

Expected transaction fields:

- `Transaction ID`
- `Client Name`
- `Beneficiary Name`
- `Remittance Information`
- `Date`
- `Amount`

## MVP Scope

- preprocess and clean transaction data
- match companies against the ESG repository
- compute a baseline ESG transaction score
- apply AI-assisted remittance risk analysis
- generate outputs usable by dashboards and demos

## Current Status

Repository initialized. Project scaffolding and implementation are in progress.
