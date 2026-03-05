---
name: User Story
about: Template for user stories in the product catalog project
title: '[USER STORY] '
labels: ''
assignees: ''
---

## User Story
**As a** registered user of the product catalog  
**I need** to create, read, update, and delete products  
**So that** I can manage the catalog inventory effectively

## Acceptance Criteria
```gherkin
Given I am an authenticated user with admin permissions
When I submit a new product with name, description, and price
Then the product is saved to the catalog and returns a success message
