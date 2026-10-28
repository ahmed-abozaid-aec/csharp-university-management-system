# University Management System

**C# and .NET 8 · Object-oriented domain models · Service separation**

## Overview

A C# console application for managing a university hierarchy, student grades and evaluation reports with local JSON storage.

Individual KAITECH C# coursework project.

## What It Does

- Manages colleges, departments, students and subjects through interactive menus.
- Supports assigned and unassigned entities and validates required fields and duplicate codes.
- Adds and updates student grades and calculates student, college and university summaries.
- Loads/saves JSON and can replace the current dataset with demonstration data after confirmation.

## How It Works

1. Open the console application and inspect the reported storage location.
2. Manage the hierarchy, relationships and grades through numbered menus.
3. Review evaluation reports and save or reload the dataset as required.

## Technical Highlights

- C# and .NET 8
- Object-oriented domain models
- Service separation
- Validation
- JSON persistence

## Scope and Limitations

- The current implementation is a console application, despite historical WPF wording in its project filename.
- Pass/fail and classification thresholds are the application's implemented rules.
- There is no graphical UI, authentication, multiuser concurrency or transactional database; save failures can propagate.

**Model or data impact:** Mutates the in-memory university hierarchy and saves it to a local JSON file.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
