# Requirements Document: Carmel

## Introduction

Carmel is an AI-driven cinematic music generation system that transforms natural language emotional prompts into narrative-structured multimedia mixtapes. The system acts as an AI Music Director, scoring life moments like a film soundtrack by interpreting emotional states, constructing cinematic arcs, curating music from Spotify data, and generating accompanying narrative and visual elements.

The system can work with either live Spotify API integration (requires Spotify Premium) or a pre-analyzed CSV dataset containing Spotify track metadata and audio features. This flexibility allows for development and deployment without mandatory API dependencies while maintaining sophisticated emotional modeling and curation capabilities.

## Glossary

- **System**: The Carmel platform
- **Scene_Interpreter**: Agent that extracts emotional and narrative structure from user prompts using LLM
- **Arc_Architect**: Agent that generates cinematic emotional arc structures using LLM
- **Soundtrack_Curator**: Agent that maps and sequences tracks from Spotify data to emotional coordinates
- **Screenwriter**: Agent that generates narrative liner notes and mixtape titles using LLM
- **Production_Designer**: Agent that generates cover art URLs (placeholder or AI-generated)
- **Mixtape**: A curated sequence of songs with narrative structure and visual identity
- **Emotional_Arc**: A 3-5 act narrative structure with valence/arousal targets
- **Valence**: Emotional positivity/negativity coordinate (-1 to +1, mapped from Spotify's 0-1 scale)
- **Arousal**: Emotional intensity/energy coordinate (0 to 1, computed from energy, tempo, loudness)
- **Act**: A segment of the emotional arc with specific emotional targets
- **Liner_Notes**: Narrative text including mixtape title, opening monologue, act transitions, and closing reflection
- **Cover_Art**: Visual representation of the mixtape (placeholder or AI-generated)
- **User**: Person submitting emotional prompts to generate mixtapes
- **Multi-Dimensional_Emotional_Space**: 6-dimensional coordinate system (valence, arousal, tempo, mode, loudness, acousticness) for precise track matching

## Requirements

### Requirement 1: Scene Interpretation

**User Story:** As a user, I want to describe my emotional state or life moment in natural language, so that the system can understand and translate it into structured emotional parameters.

#### Acceptance Criteria

1. WHEN a user submits a natural language prompt, THE Scene_Interpreter SHALL extract scene type from the prompt with nuanced emotion categories (rage, fury, grief, heartbreak, etc.)
2. WHEN a user submits a natural language prompt, THE Scene_Interpreter SHALL extract emotional state from the prompt
3. WHEN a user submits a natural language prompt, THE Scene_Interpreter SHALL extract narrative direction from the prompt
4. WHEN a user submits a natural language prompt, THE Scene_Interpreter SHALL extract intensity level from the prompt
5. WHEN a user submits a natural language prompt, THE Scene_Interpreter SHALL extract pacing preference from the prompt
6. WHEN the Scene_Interpreter processes a prompt, THE System SHALL return structured emotional intent data

### Requirement 2: Cinematic Arc Generation

**User Story:** As a user, I want my mixtape to follow a cinematic emotional journey, so that the listening experience feels like a narrative film score.

#### Acceptance Criteria

1. WHEN emotional intent is extracted, THE Arc_Architect SHALL generate an emotional arc with 3 to 5 acts
2. WHEN generating an act, THE Arc_Architect SHALL assign a valence target between -1 and +1 to that act
3. WHEN generating an act, THE Arc_Architect SHALL assign an arousal target between 0 and 1 to that act
4. WHEN generating an emotional arc, THE Arc_Architect SHALL provide explicit valence/arousal mappings for each emotion category
5. WHEN generating an emotional arc, THE Arc_Architect SHALL ensure acts form a coherent narrative progression
6. WHEN the Arc_Architect completes generation, THE System SHALL provide the emotional arc as a structured data object

### Requirement 3: Music Curation and Sequencing

**User Story:** As a user, I want songs selected from Spotify data that match my emotional journey, so that the mixtape authentically represents my feelings through existing music.

#### Acceptance Criteria

1. WHEN an emotional arc is generated, THE Soundtrack_Curator SHALL retrieve candidate tracks from Spotify data source (API or CSV dataset)
2. WHEN processing tracks, THE Soundtrack_Curator SHALL use valence coordinates mapped from Spotify's 0-1 scale to -1 to +1
3. WHEN processing tracks, THE Soundtrack_Curator SHALL use arousal coordinates computed from energy, tempo, and loudness
4. WHEN scoring tracks for an act, THE Soundtrack_Curator SHALL compute multi-dimensional emotional distance using 6 dimensions (valence, arousal, tempo, mode, loudness, acousticness)
5. WHEN scoring tracks for an act, THE Soundtrack_Curator SHALL compute semantic similarity between track metadata and emotional intent using embeddings
6. WHEN scoring tracks, THE Soundtrack_Curator SHALL apply weighted multi-factor scoring with 90% emotional weight and 10% semantic weight
7. WHEN filtering tracks, THE Soundtrack_Curator SHALL enforce maximum emotional distance threshold of 0.5 in multi-dimensional space
8. WHEN filtering tracks, THE Soundtrack_Curator SHALL apply tight padding constraints (0.05 valence, 0.10 arousal) to ensure emotional accuracy
9. WHEN no tracks meet strict criteria, THE Soundtrack_Curator SHALL use progressive fallback strategy (no random selection)
10. WHEN sequencing selected tracks, THE Soundtrack_Curator SHALL optimize for transition smoothness between consecutive tracks
11. WHEN the Soundtrack_Curator completes curation, THE System SHALL provide an ordered list of tracks mapped to acts

### Requirement 4: Narrative Generation

**User Story:** As a user, I want narrative text that frames my mixtape experience, so that the emotional journey has context and meaning like liner notes on a classic album.

#### Acceptance Criteria

1. WHEN a mixtape is generated, THE Screenwriter SHALL create a catchy mixtape title (2-6 words) that captures the emotional essence
2. WHEN a mixtape is generated, THE Screenwriter SHALL create an opening monologue that introduces the emotional theme
3. WHEN transitioning between acts, THE Screenwriter SHALL generate transition text for each act boundary
4. WHEN a mixtape is completed, THE Screenwriter SHALL create a closing reflection that concludes the narrative
5. WHEN generating liner notes, THE Screenwriter SHALL ensure narrative consistency with the emotional arc
6. WHEN the Screenwriter completes generation, THE System SHALL provide all liner notes including title as structured text

### Requirement 5: Visual Identity Generation

**User Story:** As a user, I want unique cover art that visually represents my mixtape's emotional character, so that the experience feels complete and shareable.

#### Acceptance Criteria

1. WHEN a mixtape is generated, THE Production_Designer SHALL provide cover art URL
2. WHEN generating cover art, THE System MAY use placeholder image service (e.g., picsum.photos)
3. WHEN generating cover art, THE System MAY use AI image generation API
4. WHEN using placeholder, THE Production_Designer SHALL provide consistent image dimensions (500x500)
5. WHEN the Production_Designer completes generation, THE System SHALL provide cover art as an accessible URL

### Requirement 6: Mixtape Storage and Retrieval

**User Story:** As a user, I want to access my generated mixtapes later, so that I can revisit emotional moments and share them with others.

#### Acceptance Criteria

1. WHEN a mixtape generation completes, THE System MAY store the mixtape in database
2. WHEN a mixtape is stored, THE System SHALL assign a unique identifier to that mixtape
3. WHEN a user requests a mixtape by identifier, THE System SHALL retrieve the complete mixtape data
4. WHEN retrieving a mixtape, THE System SHALL include tracks, emotional arc, liner notes, and cover art
5. WHEN a mixtape does not exist, THE System SHALL return an appropriate error response

### Requirement 7: Frontend User Experience

**User Story:** As a user, I want an intuitive and visually engaging web interface to create and experience my mixtapes, so that I can easily interact with the system.

#### Acceptance Criteria

1. THE System SHALL provide a Next.js frontend application with gradient background (indigo → purple → pink)
2. WHEN a user accesses the frontend, THE System SHALL display animated pulsing orbs in the background
3. WHEN a user accesses the frontend, THE System SHALL display a prompt input interface with gradient buttons
4. WHEN a user submits a prompt, THE Frontend SHALL call the /generate-mixtape endpoint
5. WHEN a mixtape is generated, THE Frontend SHALL display the cover art with purple ring glow effect on hover
6. WHEN a mixtape is generated, THE Frontend SHALL display the mixtape title as the main heading
7. WHEN a mixtape is generated, THE Frontend SHALL display the liner notes
8. WHEN a mixtape is generated, THE Frontend SHALL display the track listing in responsive tiled grid (1/2/3 columns)
9. WHEN displaying tracks, THE Frontend SHALL use card-based design with gradient backgrounds per act
10. WHEN displaying tracks, THE Frontend SHALL show track number badge in top-right corner
11. WHEN displaying the interface, THE Frontend SHALL apply cinematic typography using serif and sans fonts
12. WHEN applying visual effects, THE Frontend SHALL use backdrop blur for glass-morphism effect

### Requirement 8: Emotional Arc Visualization

**User Story:** As a user, I want to see a visual representation of my emotional arc with interactive narrative, so that I can understand the journey my mixtape takes me on.

#### Acceptance Criteria

1. WHEN a mixtape is generated, THE System SHALL compute emotional arc visualization data
2. WHEN displaying visualization, THE Frontend SHALL show a single unified emotional journey chart (not separate valence/arousal graphs)
3. WHEN displaying visualization, THE Frontend SHALL combine valence and arousal into emotional intensity metric for presentation
4. WHEN displaying visualization, THE Frontend SHALL apply dynamic Y-axis scaling with 15% padding to amplify visual arc
5. WHEN displaying visualization, THE Frontend SHALL show act boundaries as vertical reference lines
6. WHEN no track is hovered, THE Frontend SHALL display 2-line journey summary from overall theme
7. WHEN a track is hovered, THE Frontend SHALL display 2-line context about how that track fits the journey
8. WHEN narrative text changes, THE Frontend SHALL apply fade transitions (300ms)
9. WHEN displaying visualization, THE Frontend SHALL use gradient fill (indigo → purple → pink)

### Requirement 9: API Architecture

**User Story:** As a developer, I want a RESTful API architecture, so that I can integrate Carmel into various applications and interfaces.

#### Acceptance Criteria

1. THE System SHALL expose a POST endpoint at /generate-mixtape for mixtape generation
2. THE System SHALL expose a GET endpoint at /mixtape/{id} for mixtape retrieval (if storage implemented)
3. WHEN any endpoint is called, THE System SHALL accept and return JSON formatted data
4. WHEN the /generate-mixtape endpoint is called, THE System SHALL handle requests asynchronously
5. WHEN an API error occurs, THE System SHALL return appropriate HTTP status codes and error messages

### Requirement 10: Emotional Coordinate Mapping

**User Story:** As a system architect, I want a multi-dimensional emotional coordinate system, so that track selection is emotionally accurate and nuanced.

#### Acceptance Criteria

1. THE System SHALL represent emotional states using 6-dimensional space (valence, arousal, tempo, mode, loudness, acousticness)
2. WHEN mapping valence, THE System SHALL convert Spotify's 0-1 scale to -1 (negative) to +1 (positive)
3. WHEN mapping arousal, THE System SHALL compute from energy, tempo, and loudness (0 to 1 scale)
4. WHEN computing emotional distance, THE System SHALL calculate Euclidean distance in 6-dimensional space
5. WHEN the System provides emotional arc data, THE System SHALL include valence and arousal as numeric arrays for visualization

### Requirement 11: Backend Service Architecture

**User Story:** As a system architect, I want a scalable Python backend with flexible data sources, so that the system can work with or without live API access.

#### Acceptance Criteria

1. THE System SHALL implement the backend using Python with FastAPI framework
2. THE System SHALL run the backend service on port 8000
3. WHEN handling mixtape generation, THE System SHALL process AI calls asynchronously
4. WHEN handling requests, THE System SHALL maintain stateless operation for the generation endpoint
5. THE System SHALL support Spotify data from either CSV dataset or Spotify API (requires Premium)
6. THE System SHALL integrate with LLM API for text generation (configurable provider)
7. THE System SHALL integrate with Embedding API for semantic similarity computation
8. THE System SHALL use provider factory pattern for flexible LLM/embedding provider configuration

### Requirement 12: Transition Smoothness Optimization

**User Story:** As a user, I want smooth transitions between songs, so that the mixtape flows naturally without jarring changes.

#### Acceptance Criteria

1. WHEN sequencing tracks, THE Soundtrack_Curator SHALL compute transition scores between consecutive track pairs
2. WHEN computing transition scores, THE Soundtrack_Curator SHALL consider tempo differences
3. WHEN computing transition scores, THE Soundtrack_Curator SHALL consider key compatibility
4. WHEN computing transition scores, THE Soundtrack_Curator SHALL consider energy level changes
5. WHEN optimizing sequence, THE Soundtrack_Curator SHALL maximize overall transition smoothness while maintaining emotional arc fidelity

### Requirement 13: Error Handling and Resilience

**User Story:** As a user, I want the system to handle errors gracefully, so that I receive helpful feedback when something goes wrong rather than cryptic failures.

#### Acceptance Criteria

1. WHEN a data source access fails, THE System SHALL return a descriptive error message to the user
2. WHEN an LLM API call fails, THE System SHALL return a descriptive error message to the user
3. WHEN an embedding API call fails, THE System SHALL return a descriptive error message to the user
4. WHEN a database operation fails, THE System SHALL return a descriptive error message to the user
5. WHEN an invalid mixtape ID is requested, THE System SHALL return a 404 status with appropriate message
6. WHEN invalid input is provided, THE System SHALL validate and return a 400 status with validation errors
7. WHEN any error occurs, THE System SHALL log the error details for debugging purposes

### Requirement 14: Data Source Flexibility

**User Story:** As a developer, I want the system to work with different data sources, so that I can develop and deploy without mandatory external API dependencies.

#### Acceptance Criteria

1. THE System SHALL support loading track data from CSV file with Spotify metadata
2. THE System SHALL support loading track data from Spotify API (requires Premium account)
3. WHEN using CSV data source, THE System SHALL load pre-computed audio features
4. WHEN using Spotify API, THE System SHALL fetch audio features in real-time
5. THE System SHALL use consistent data models regardless of data source
6. THE System SHALL configure data source via environment variables
