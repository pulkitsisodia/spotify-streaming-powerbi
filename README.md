# Spotify Streaming History Dashboard (Power BI)

An interactive Power BI dashboard built on personal Spotify streaming history from 2013 to 2024. The report uses a star schema data model, explicit DAX measures, and a dark theme modeled after Spotify's interface.

![Dashboard Preview](spotify_dashboard_preview.png)

## Key metrics (2013–2024)

- **Total streams:** 235K
- **Total hours:** 8.31K
- **Shuffle rate:** 76.49%
- **Skip rate:** 5.14%

## Data model

The model follows a star schema with single-direction, one-to-many relationships from dimensions to the central fact table:

- `fact_stream`: streaming events, platform, shuffle/skip flags, `Minutes Played`, `Stream Date`
- `dim_artist`: unique artists (`artist_name`)
- `dim_album`: unique albums
- `dim_track`: unique tracks (`track_name`)
- `Dim_Date`: DAX calendar table marked as a date table, with `Year`, `Year Month`, and a numeric `Year Month Sort` column to keep chronological order across visuals
- `_Measures`: dedicated measure table holding all DAX calculations

## Core DAX measures

```dax
Total Hours = DIVIDE ( SUM ( fact_stream[Minutes Played] ), 60 )

Total Streams = COUNTROWS ( fact_stream )

Skip Rate = DIVIDE (
    COUNTROWS ( FILTER ( fact_stream, fact_stream[Is Skipped] = TRUE () ) ),
    [Total Streams]
)

Shuffle Rate = DIVIDE (
    COUNTROWS ( FILTER ( fact_stream, fact_stream[Is Shuffle] = TRUE () ) ),
    [Total Streams]
)