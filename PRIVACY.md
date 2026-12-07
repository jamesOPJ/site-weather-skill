# Site Weather — Privacy Policy

Last updated: 7 December 2026

Site Weather is an Atlassian Forge app for Jira. This policy explains what data it uses.

## What the app reads
- Jira work items in projects where a job site is set: summary, labels, due date, status, assignee, and "blocks" links. These are read inside Atlassian, with the permissions of the person using the app (or the app's own permissions for the hourly check).
- The job site, shift hours and weather limits that a project admin saves (stored as a Jira project property).
- For "Who to tell": team names and member names from Atlassian Teamwork Graph, read with the viewer's own permissions.

## What leaves Atlassian
- Only the job site's coordinates are sent to Open-Meteo (open-meteo.com) to get the forecast, plus the place name a project admin types into the job-site search. No work item content and no names are ever sent.

## What the app stores
All storage is Atlassian Forge app storage, inside Atlassian:
- Forecasts for a site (expire after 1 day), the latest check result per work item (3 days), alert markers (30 days).
- Team and member names for "Who to tell", per viewer, for 1 hour.
The app does not store data on any other server and does not use cookies, analytics or tracking.

## What the app writes to Jira
Due dates and comments when a user moves a job or tells people (as that user), comments from the hourly check, and the read-only "Site weather" field.

## Removing data
Uninstalling the app removes its Forge storage. The project property `site-weather` can be deleted by a project admin.

## Contact
Questions: https://github.com/jamesOPJ/site-weather-skill/issues
