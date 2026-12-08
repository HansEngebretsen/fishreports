Developer Brief: WDFW Salmon Fishing Data Dashboard Redesign & Verification
1. Unified Core Concept & Intent
The objective is to provide an interactive, streamlined application that allows anglers to visually correlate saltwater catch success and angler effort against river/lock escapement counts across Puget Sound. The user must be able to seamlessly filter data without visual distortion, ensuring the layout immediately communicates the relationship between fish passage numbers and creel catch reports on a mobile device or high-density display.

2. Strict Requirements & Data Specifications
Data Sources & Timeframes
Target Window: June through November.

Target Years: 2023, 2024, 2025, and 2026.

Marine Areas: Area 10 (Seattle/Bremerton) and Area 11 (Tacoma-Vashon).

Escapement/Passage Data: USACE Ballard Locks fish ladder counts (for MA 10) and Puyallup River counts (for MA 11).

Creel Data (WDFW): Retained Chinook, retained Coho, retained Pinks, and recorded angler trips.

Visual & Charting Requirements
Synchronized Scale: All metric types (retained catch, recorded trips, lock/escapement counts) must be plotted on a single, synchronized 0–40,000 Y-axis scale. Do not use dual-axis charts to prevent visual distortion of the relationship between effort and catch.

Multi-Metric Line Charts: Primary visualization must be an interactive line chart displaying the three core metrics simultaneously.

Verification Tables: Include raw data tables beneath or alongside charts allowing users to verify exact counts for catch, trips, and escapement.

Interactive Controls & Filters
Year Iteration/Slider: Allow toggling between individual years (2023, 2024, 2025, 2026).

Month Selection: Allow filtering specifically within the June–November window.

Area Multi-Select: Allow filtering by Marine Area 10 alone, Marine Area 11 alone, or both combined.

Pink Salmon Toggle: Include an isolated control to turn Pink Salmon data on or off. Odd-year pink runs cause massive data spikes; users must be able to toggle this off to maintain clear baseline visibility of Chinook and Coho trends.

Default UI State
Default Timeframe: The visualization must load displaying the 4-Year Average (2023–2026).

Default Scale: 0–40,000 static Y-axis.

3. Developer Tasks
Task 1: Data Verification
Audit all mock datasets or live WDFW/USACE API endpoints currently feeding the application.

Verify that Ballard Locks data accurately maps to MA 10 parameters and Puyallup River data maps to MA 11 parameters.

Confirm the 4-year aggregations and month-over-month averages calculate correctly.

Ensure the Pink Salmon toggle cleanly removes/adds those specific figures without breaking the underlying Chinook/Coho/Effort data structures.

Task 2: Mobile & High-Density UX/UI Redesign
Simplify the Interface: Strip away redundant UI containers or complex navigation. The multi-metric line chart and the filter controls are the core focus.

Mobile-First Legibility: Redesign the chart components, tooltips, and verification tables to render reliably on mobile screens and high-density displays without horizontal scrolling or overlap.

Control Accessibility: Ensure the year slider, month selector, area multi-select, and pink salmon toggle are touch-friendly and persistently accessible without cluttering the primary visualization space.