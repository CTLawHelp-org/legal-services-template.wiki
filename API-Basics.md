# API Basics

The API allows the frontend to communicate with the Drupal backend. Our current frontend uses Angular to accomplish this, but any framework with the ability to interact with a REST API should work. With Drupal being used as our backend, the API has been setup with similiar functions to allow the frontend to keep some of the design concepts available in Drupal.

## Nodes

Drupal Nodes are used as the main content and pages in the frontend. Nodes are able to be queried either by their **ID** or a **Path** that has been set.

GET Node by ID: [Drupal URL]/api/v1/node/[nid or multiple nids]

All of the Node Paths are setup in a single API call that can be used to find the correct Node ID:
[Drupal URL]/api/v1/paths

## Menu

A custom API function is used to provide the Menu API call in a Parent / Child format that can be easily used as a dropdown menu. Formatting things before it gets to the frontend can save a lot of code and time:
[Drupal URL]/api/v1/getmenu

## Variables

Commonly used bits of text are setup as Taxonomy Terms and feature a Custom API call to provide quick access: [Drupal URL]/api/v1/getvars

## NSMI

The Self-Help feature uses the NSMI Taxonomy for its structure and content organization. Two main API calls will allow you to display navigation or content for a specific Category.

NSMI Structure (Formatted in a parent / child arrangement to make navigation easier): [Drupal URL]/api/v1/nsmi

NSMI Content: [Drupal URL]/api/v1/nsmicontent/[tid]

## Triage

The Triage feature uses Taxonomy for its structure and content organization. Input Calls are used to provide the information that the user will interact with.

Input API Call (contains both Triage Status / Triage Issues): [Drupal URL]/api/v1/triagefull

Triage Issues contain references to the content that should display for each Issue, the Node API Call is then used to gather all of these Nodes for display