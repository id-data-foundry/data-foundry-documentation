---
layout: default
title: Activity Logger Guide
nav_order: 7
parent: Tools
---

# Activity Logger Guide

## Introduction

The Activity Logger is a tool within DataFoundry that allows users to log various activities, both instantaneous ("direct event activities") and continuous ("state activities"), to a dataset. This guide will walk you through setting up and using the Activity Logger.

## Setup
1.  **Navigate to the Setup Page:**
    *   Log in to DataFoundry.
    *   Go to `{{ site.external_base_urls.datafoundryurl }}/tools/actilogger` in your browser.
2.  **1. Select project and dataset:**
    *   Use the dropdown menus to select an existing project and a dataset within that project.
    *   Ensure the selected dataset is active and has an API token configured.
3.  **2. Configuration:**
    *   **Direct Event Activities:** Enter the names of instantaneous events (e.g., "Drinking Water", "Button Press") and click **Add**.
    *   **State Activities:** Enter the names of continuous activities with a start and end time (e.g., "Reading", "Working", "Sleeping") and click **Add**.
    *   Each category supports up to **30 activities**. Changes are saved automatically to the dataset configuration when added, edited, or removed (by clicking the `x` button).
    *   **Customize or rename buttons:** Click any activity chip to open the **Edit Activity Button** modal, where you can rename the button (previously logged records keep their original name), pick an emoji, and choose a hex color.
    *   **Import activities from another dataset:** Open the collapsible **Import activities from another dataset** panel (expanded automatically when a dataset has no activities configured yet). Source datasets are grouped into *Same project* and *Other projects*. Importing appends non-duplicate activities and copies their emoji/color styles without overwriting existing ones.
4.  **3. Use activity logger:**
    *   If the selected project has participants, choose a participant from the dropdown in this section before opening or sharing the link. When a project has no participants, the selector is hidden and links default to `NO_PARTICIPANT`.
    *   Click **Start Activity Logger** or scan the generated QR code to open the logger interface.

## Using the Activity Logger
1.  **Access the Logger Interface:**
    *   Use the button or QR code from step **3. Use activity logger**, or navigate directly to `{{ site.external_base_urls.datafoundryurl }}/tools/actilogger/logger/<projectId>/<datasetId>/<datasetToken>/<participantId>`. Replace the placeholders with your project ID, dataset ID, dataset API token, and participant ID (e.g., `NO_PARTICIPANT` for open-participation datasets).
    *   The logger uses a compact layout with automatic Light/Dark mode following your device's appearance setting. The header displays the project/dataset name, participant pill, and network/send indicator.
2.  **Logging Direct Events:**
    *   Click the button for a direct event activity. A brief visual cue confirms that the event has been logged.
3.  **Logging State Activities:**
    *   Click a state activity button once to start it. The button visually highlights (using its configured color with contrast-adjusted text) to indicate it is "on", logging `<activity_name>:on`.
    *   Click the same button again to stop it, logging `<activity_name>:off`.
    *   When one or more state activities are active, a **`Stop all (N)`** button appears in the header to stop all active states at once (logging `:off` for each and recording a single summary entry in **Recent events**).
4.  **Adding Buttons on the Fly:**
    *   Both the Direct Events and State Activities sections end with an **Add button** (`+`) card that opens a modal to add a new button to that category (up to 30 per category).
    *   For logged-in users with edit access to the dataset, new buttons are saved to the server configuration. For participants and non-editors, they are stored in the browser's `localStorage` (scoped to the dataset and participant).
5.  **Comments and Recent Events:**
    *   A **Comments** panel sits on the right side on wider screens (`≥ 768px`) and stacks below the activity buttons on smartphones. Press `Ctrl+Enter` / `Cmd+Enter` (or click the submit button) to log a comment.
    *   Below the comment box, **Recent events** lists up to the 5 most recent events logged during the current session with `HH:MM:SS` timestamps.

## Data Visualization
On the setup page, after selecting a dataset, an **Activity Timeline Visualization** displays a Vega-Lite timeline chart of previously logged activities for the last 7 days, including comments, direct events, and state activity durations:

*   Paired `:on` / `:off` state activities are connected by a rounded rule with inward-pointing triangle start/end markers, regardless of duration.
*   Unpaired `:on` or `:off` events appear on the activity's base row with `(on)` / `(off)` tooltips.
*   Comments appear as diamond markers alongside activity events.
