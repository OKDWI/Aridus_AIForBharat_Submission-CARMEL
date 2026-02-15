# Design Document: Carmel

## Overview

Carmel is an agent-based orchestration system that transforms natural language emotional prompts into cinematic multimedia mixtapes. The system employs five specialized agents working in a pipeline to interpret emotions, construct narrative arcs, curate music, generate text, and provide visuals.

The architecture follows a RESTful API design with a Python FastAPI backend, Next.js frontend, and integrations with external APIs (LLM, Embedding). The core innovation is the multi-dimensional emotional coordinate mapping system that translates subjective feelings into mathematical space, enabling algorithmic music curation that feels emotionally authentic.

The system supports flexible data sources - either a CSV dataset with pre-analyzed Spotify track metadata or live Spotify API integration (requires Premium) - allowing development and deployment without mandatory external music API dependencies.

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                   Frontend (Next.js + React)                 │
│  - Gradient animated background with pulsing orbs            │
│  - Prompt input with gradient buttons                        │
│  - Cover art with glow effects                               │
│  - Tiled track grid with act-based gradients                 │
│  - Interactive emotional arc visualization                   │
│  - Glass-morphism UI effects                                 │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP/JSON
┌─────────────────────▼───────────────────────────────────────┐
│                   Backend (FastAPI - Port 8000)              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Agent Orchestration Pipeline                │  │
│  │  1. Scene Interpreter (LLM-based)                     │  │
│  │  2. Arc Architect (LLM-based)                         │  │
│  │  3. Soundtrack Curator (Multi-dimensional matching)   │  │
│  │  4. Screenwriter (LLM-based)                          │  │
│  │  5. Production Designer (Placeholder/AI)              │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Provider Factory Pattern                    │  │
│  │  - LLM Provider (OpenAI, Anthropic, etc.)             │  │
│  │  - Embedding Provider (OpenAI, etc.)                  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────┬────────┬──────────────────────────────────────────────┘
      │        │
      ▼        ▼
   Spotify   LLM/Embedding
   Data      APIs
   (CSV or   (Configurable)
   API)
```

### Agent Pipeline Flow

1. **Scene Interpreter Agent**: 
   - Receives user prompt → Calls LLM API
   - Extracts structured emotional intent with nuanced emotion categories
   - Categories include: rage, fury, grief, heartbreak, triumph, etc.
   - Returns: scene type, emotional state, narrative direction, intensity, pacing

2. **Arc Architect Agent**: 
   - Receives emotional intent → Calls LLM API
   - Generates 3-5 act structure with explicit valence/arousal mappings
   - Each emotion category has specific coordinate ranges
   - Returns: acts with valence/arousal targets and descriptions

3. **Soundtrack Curator Agent**: 
   - Receives emotional arc → Loads tracks from data source (CSV or Spotify API)
   - Computes 6-dimensional emotional coordinates (valence, arousal, tempo, mode, loudness, acousticness)
   - Computes semantic similarity using Embedding API
   - Applies weighted scoring (90% emotional, 10% semantic)
   - Enforces strict filtering (max distance 0.5, tight padding)
   - Uses progressive fallback (no random selection)
   - Optimizes sequence for transition smoothness
   - Returns: ordered track list mapped to acts

4. **Screenwriter Agent**: 
   - Receives emotional arc + track list → Calls LLM API
   - Generates: mixtape title (2-6 words), opening monologue, act transitions, closing reflection
   - Returns: complete liner notes with title

5. **Production Designer Agent**: 
   - Receives emotional arc + narrative
   - Returns: cover art URL (placeholder service like picsum.photos or AI-generated)

### Technology Stack

- **Backend**: Python 3.11+, FastAPI, asyncio for concurrent API calls
- **Frontend**: Next.js 14+, React, TypeScript, Recharts for visualization
- **Data Source**: CSV file with Spotify metadata OR Spotify Web API (Premium required)
- **External APIs**:
  - LLM API (OpenAI, Anthropic, or compatible) - configurable via provider factory
  - Embedding API (OpenAI or compatible) - for semantic similarity
  - Optional: Image generation API for cover art

## Components and Interfaces

### Core Data Models

#### EmotionalIntent
```python
class EmotionalIntent:
    scene_type: str          # e.g., "rage", "fury", "grief", "heartbreak", "triumph"
    emotional_state: str     # e.g., "melancholic", "euphoric", "contemplative"
    narrative_direction: str # e.g., "descent", "ascent", "circular"
    intensity: float         # 0.0 to 1.0
    pacing: str             # "slow", "medium", "fast"
```

#### Act
```python
class Act:
    act_number: int
    valence_target: float    # -1.0 to +1.0
    arousal_target: float    # 0.0 to 1.0
    description: str         # narrative description of this act
```

#### EmotionalArc
```python
class EmotionalArc:
    acts: List[Act]          # 3-5 acts
    overall_theme: str       # overarching narrative theme
```

#### Track
```python
class Track:
    spotify_id: str
    title: str
    artist: str
    album: str
    duration_ms: int
    audio_features: AudioFeatures
    valence: float           # -1.0 to +1.0 (mapped from Spotify's 0-1)
    arousal: float           # 0.0 to 1.0 (computed from energy, tempo, loudness)
    preview_url: Optional[str]
```

#### AudioFeatures
```python
class AudioFeatures:
    valence: float           # 0.0 to 1.0 (from Spotify)
    energy: float            # 0.0 to 1.0
    tempo: float             # BPM
    loudness: float          # dB
    danceability: float      # 0.0 to 1.0
    acousticness: float      # 0.0 to 1.0
    key: int                 # 0-11 (pitch class)
    mode: int                # 0 (minor) or 1 (major)
```

#### MixtapeTrack
```python
class MixtapeTrack:
    track: Track
    act_number: int
    position_in_act: int
    transition_score: float  # smoothness score with next track
```

#### LinerNotes
```python
class LinerNotes:
    title: str                       # Catchy mixtape title (2-6 words)
    opening_monologue: str
    act_transitions: Dict[int, str]  # act_number -> transition text
    closing_reflection: str
```

#### Mixtape
```python
class Mixtape:
    id: str                  # UUID
    user_prompt: str
    emotional_intent: EmotionalIntent
    emotional_arc: EmotionalArc
    tracks: List[MixtapeTrack]
    liner_notes: LinerNotes
    cover_art_url: str
    visualization_data: VisualizationData
    created_at: datetime
    share_count: int
```

#### VisualizationData
```python
class VisualizationData:
    valence_points: List[float]    # valence at each track position
    arousal_points: List[float]    # arousal at each track position
    act_boundaries: List[int]      # track indices where acts change
```

### Agent Interfaces

#### SceneInterpreterAgent
```python
class SceneInterpreterAgent:
    def __init__(self, llm_provider: LLMProviderAdapter):
        """Initialize with configurable LLM provider."""
        
    async def interpret(self, prompt: str) -> EmotionalIntent:
        """
        Calls LLM API with structured prompt to extract emotional parameters.
        Uses nuanced emotion categories (rage, fury, grief, heartbreak, etc.)
        Returns EmotionalIntent object.
        """
```

#### ArcArchitectAgent
```python
class ArcArchitectAgent:
    def __init__(self, llm_provider: LLMProviderAdapter):
        """Initialize with configurable LLM provider."""
        
    async def generate_arc(self, intent: EmotionalIntent) -> EmotionalArc:
        """
        Calls LLM API to generate 3-5 act structure with valence/arousal targets.
        Provides explicit coordinate mappings for each emotion category:
        - Rage: valence -0.8 to -0.6, arousal 0.8 to 1.0
        - Grief: valence -0.7 to -0.5, arousal 0.3 to 0.5
        - Heartbreak: valence -0.6 to -0.4, arousal 0.4 to 0.6
        - etc.
        Ensures narrative coherence and emotional progression.
        Returns EmotionalArc object.
        """
```

#### SoundtrackCuratorAgent
```python
class SoundtrackCuratorAgent:
    def __init__(
        self, 
        track_loader: TrackLoader,
        embedding_provider: EmbeddingProviderAdapter
    ):
        """
        Initialize with track data source and embedding provider.
        TrackLoader can be CSVTrackLoader or SpotifyAPILoader.
        """
    
    async def curate(
        self, 
        arc: EmotionalArc, 
        intent: EmotionalIntent
    ) -> List[MixtapeTrack]:
        """
        1. Load candidate tracks from data source
        2. Compute 6-dimensional emotional coordinates for each track
        3. Score tracks against act targets using multi-dimensional distance
        4. Apply weighted scoring (90% emotional, 10% semantic)
        5. Filter with strict constraints (max distance 0.5, tight padding)
        6. Use progressive fallback if needed (no random selection)
        7. Select best tracks per act
        8. Optimize sequence for transition smoothness
        Returns ordered list of MixtapeTrack objects.
        """
    
    def compute_arousal(self, features: AudioFeatures) -> float:
        """
        Derives arousal from energy, tempo, and loudness.
        Formula: arousal = 0.5 * energy + 0.3 * normalized_tempo + 0.2 * normalized_loudness
        """
    
    def compute_emotional_distance(
        self, 
        track: Track,
        target_valence: float,
        target_arousal: float
    ) -> float:
        """
        Euclidean distance in 6-dimensional space:
        - Valence difference
        - Arousal difference
        - Normalized tempo difference
        - Mode difference (major/minor)
        - Normalized loudness difference
        - Acousticness difference
        """
    
    async def compute_semantic_similarity(
        self,
        track: Track,
        intent: EmotionalIntent
    ) -> float:
        """
        Uses Embedding API to compute cosine similarity between
        track metadata (title, artist) and emotional intent.
        """
    
    def score_track(
        self,
        emotional_distance: float,
        semantic_similarity: float,
        weight_emotional: float = 0.9,
        weight_semantic: float = 0.1
    ) -> float:
        """
        Weighted scoring: lower emotional distance is better, higher semantic similarity is better.
        Score = weight_emotional * (1 - normalized_distance) + weight_semantic * similarity
        """
    
    def filter_tracks(
        self,
        scored_tracks: List[Tuple[Track, float]],
        target_valence: float,
        target_arousal: float,
        max_distance: float = 0.5,
        valence_padding: float = 0.05,
        arousal_padding: float = 0.10
    ) -> List[Track]:
        """
        Applies strict filtering:
        - Maximum emotional distance threshold (0.5)
        - Tight padding constraints (0.05 valence, 0.10 arousal)
        - Progressive fallback if no tracks meet criteria
        """
    
    def optimize_sequence(
        self,
        tracks: List[MixtapeTrack]
    ) -> List[MixtapeTrack]:
        """
        Reorders tracks within acts to maximize transition smoothness.
        Considers tempo, key, energy changes between consecutive tracks.
        """
    
    def compute_transition_score(
        self,
        track1: Track,
        track2: Track
    ) -> float:
        """
        Computes smoothness score based on:
        - Tempo difference (smaller is better)
        - Key compatibility (circle of fifths distance)
        - Energy delta (smaller is better)
        Returns score 0.0 to 1.0 (higher is smoother)
        """
```

#### ScreenwriterAgent
```python
class ScreenwriterAgent:
    def __init__(self, llm_provider: LLMProviderAdapter):
        """Initialize with configurable LLM provider."""
        
    async def generate_liner_notes(
        self,
        arc: EmotionalArc,
        tracks: List[MixtapeTrack],
        intent: EmotionalIntent
    ) -> LinerNotes:
        """
        Calls LLM API to generate:
        - Catchy mixtape title (2-6 words)
        - Opening monologue introducing the emotional theme
        - Transition text for each act boundary
        - Closing reflection concluding the narrative
        Returns LinerNotes object with title.
        """
```

#### ProductionDesignerAgent
```python
class ProductionDesignerAgent:
    async def generate_cover_art(
        self,
        arc: EmotionalArc,
        liner_notes: LinerNotes
    ) -> str:
        """
        Returns cover art URL.
        Current implementation: placeholder service (picsum.photos/500)
        Future: AI image generation with mood-derived prompts
        """
```

### API Endpoints

#### POST /generate-mixtape
```python
Request:
{
    "prompt": str  # User's natural language emotional prompt
}

Response:
{
    "mixtape_id": str,
    "mixtape": Mixtape  # Full mixtape object with title in liner_notes
}
```

#### GET /mixtape/{id}
```python
Response:
{
    "mixtape": Mixtape  # Full mixtape object
}

Error (404):
{
    "error": "Mixtape not found"
}
```

## Data Models

### Multi-Dimensional Emotional Coordinate System

The system uses a 6-dimensional emotional space for precise track matching:

1. **Valence (x-axis)**: -1.0 (negative/unpleasant) to +1.0 (positive/pleasant)
   - Mapped from Spotify's 0-1 scale: `valence_mapped = (spotify_valence * 2) - 1`

2. **Arousal (y-axis)**: 0.0 (calm/low energy) to 1.0 (intense/high energy)
   - Computed from: `arousal = 0.5 * energy + 0.3 * norm_tempo + 0.2 * norm_loudness`

3. **Tempo**: Normalized BPM (0.0 to 1.0)
   - `norm_tempo = (tempo - 60) / 120`

4. **Mode**: 0 (minor) or 1 (major)
   - Affects emotional tone

5. **Loudness**: Normalized dB (0.0 to 1.0)
   - `norm_loudness = (loudness + 60) / 60`

6. **Acousticness**: 0.0 to 1.0
   - Affects texture and intimacy

**Emotion Category Mappings:**
- **Rage**: valence -0.8 to -0.6, arousal 0.8 to 1.0, high tempo, minor mode
- **Fury**: valence -0.7 to -0.5, arousal 0.9 to 1.0, high tempo
- **Grief**: valence -0.7 to -0.5, arousal 0.3 to 0.5, slow tempo, minor mode
- **Heartbreak**: valence -0.6 to -0.4, arousal 0.4 to 0.6, medium tempo
- **Melancholic**: valence -0.6 to -0.3, arousal 0.2 to 0.4, slow tempo
- **Euphoric**: valence +0.8 to +1.0, arousal 0.8 to 1.0, high tempo, major mode
- **Peaceful**: valence +0.5 to +0.7, arousal 0.1 to 0.3, slow tempo

**Multi-Dimensional Distance Formula:**
```python
def compute_emotional_distance(track: Track, target: Act) -> float:
    # Normalize all dimensions to 0-1 scale for fair weighting
    valence_diff = abs(track.valence - target.valence_target) / 2.0  # -1 to +1 range
    arousal_diff = abs(track.arousal - target.arousal_target)
    
    # Normalize tempo (60-180 BPM typical range)
    track_tempo_norm = (track.audio_features.tempo - 60) / 120
    target_tempo_norm = derive_target_tempo(target)  # from arousal/pacing
    tempo_diff = abs(track_tempo_norm - target_tempo_norm)
    
    # Mode difference (0 or 1)
    mode_diff = abs(track.audio_features.mode - derive_target_mode(target))
    
    # Normalize loudness (-60 to 0 dB typical range)
    track_loudness_norm = (track.audio_features.loudness + 60) / 60
    target_loudness_norm = derive_target_loudness(target)  # from arousal
    loudness_diff = abs(track_loudness_norm - target_loudness_norm)
    
    # Acousticness (0-1)
    acousticness_diff = abs(track.audio_features.acousticness - derive_target_acousticness(target))
    
    # Euclidean distance in 6D space
    distance = math.sqrt(
        valence_diff**2 +
        arousal_diff**2 +
        tempo_diff**2 +
        mode_diff**2 +
        loudness_diff**2 +
        acousticness_diff**2
    )
    
    return distance
```

**Filtering Constraints:**
```python
def filter_tracks(tracks, target_valence, target_arousal):
    # Maximum distance threshold
    MAX_DISTANCE = 0.5
    
    # Tight padding for valence/arousal
    VALENCE_PADDING = 0.05
    AROUSAL_PADDING = 0.10
    
    filtered = []
    for track in tracks:
        distance = compute_emotional_distance(track, target)
        
        # Hard constraint: max distance
        if distance > MAX_DISTANCE:
            continue
        
        # Tight padding constraints
        if abs(track.valence - target_valence) > VALENCE_PADDING:
            continue
        if abs(track.arousal - target_arousal) > AROUSAL_PADDING:
            continue
        
        filtered.append(track)
    
    # Progressive fallback if no tracks found
    if not filtered:
        # Relax padding slightly, but keep max distance
        filtered = [t for t in tracks if compute_emotional_distance(t, target) <= MAX_DISTANCE]
    
    return filtered
```

### Transition Smoothness Algorithm

```python
def compute_transition_score(track1: Track, track2: Track) -> float:
    # Tempo similarity (0-1, higher is better)
    tempo_diff = abs(track1.audio_features.tempo - track2.audio_features.tempo)
    tempo_score = 1.0 - min(tempo_diff / 60.0, 1.0)  # normalize by 60 BPM
    
    # Key compatibility using circle of fifths
    key_distance = min(
        abs(track1.audio_features.key - track2.audio_features.key),
        12 - abs(track1.audio_features.key - track2.audio_features.key)
    )
    key_score = 1.0 - (key_distance / 6.0)  # max distance is 6 (tritone)
    
    # Energy similarity
    energy_diff = abs(track1.audio_features.energy - track2.audio_features.energy)
    energy_score = 1.0 - energy_diff
    
    # Weighted combination
    transition_score = (
        0.4 * tempo_score +
        0.3 * key_score +
        0.3 * energy_score
    )
    
    return transition_score
```

## Frontend Design

### Visual Design System

**Color Palette:**
- Background: Gradient from indigo (#6366f1) → purple (#8b5cf6) → pink (#ec4899)
- Act 1 gradient: Indigo
- Act 2 gradient: Purple
- Act 3+ gradient: Pink/Rose
- Arc visualization: Gradient fill matching background

**Animated Elements:**
- 3 pulsing orbs floating in background
- Gradient buttons with hover scale effects
- Cover art with purple ring glow on hover
- Track cards with hover scale and shadow
- Fade transitions for narrative text (300ms)

**Typography:**
- Headings: Serif font (font-serif)
- Body: Sans-serif font (font-sans)
- Mixtape title: 2xl-3xl, font-light
- Track titles: Medium weight
- Narrative text: Italic, serif

**Layout:**
- Responsive tiled grid for tracks (1/2/3 columns)
- Card-based design with backdrop blur
- Glass-morphism effects throughout
- Track number badges in top-right corner

### Emotional Arc Visualization

**Design Principles:**
- Single unified chart (not separate valence/arousal)
- Combine valence and arousal into "emotional intensity" for presentation
- Dynamic Y-axis scaling with 15% padding to amplify visual arc
- Act boundaries shown as vertical dashed lines
- Interactive narrative area above chart

**Interaction:**
- Default state: 2-line journey summary from overall theme
- On hover: 2-line context about how that track fits the journey
- Fade transitions between narrative states (300ms)
- Tooltip shows track name and artist

**Visual Styling:**
- Gradient area fill (indigo → purple → pink)
- Smooth curve interpolation
- Minimal axis labels (hidden for clean look)
- Hover instruction text below chart

## Provider Factory Pattern

```python
class ProviderFactory:
    """Factory for creating LLM and embedding providers based on configuration."""
    
    def create_llm_provider(self) -> LLMProviderAdapter:
        """
        Creates LLM provider based on environment variables.
        Supports: OpenAI, Anthropic, or custom providers.
        """
    
    def create_embedding_provider(self) -> EmbeddingProviderAdapter:
        """
        Creates embedding provider based on environment variables.
        Supports: OpenAI or custom providers.
        """
```

## Data Source Configuration

### CSV Data Source
```python
class CSVTrackLoader:
    """Loads tracks from CSV file with Spotify metadata."""
    
    def __init__(self, csv_path: str):
        """Initialize with path to CSV file."""
    
    def load_tracks(self) -> List[Track]:
        """
        Loads all tracks from CSV.
        Expected columns: spotify_id, title, artist, album, duration_ms,
        valence, energy, tempo, loudness, danceability, acousticness, key, mode
        """
```

### Spotify API Data Source
```python
class SpotifyAPILoader:
    """Loads tracks from Spotify API (requires Premium)."""
    
    def __init__(self, client_id: str, client_secret: str):
        """Initialize with Spotify API credentials."""
    
    async def load_tracks(self, query: str) -> List[Track]:
        """
        Searches Spotify and fetches audio features.
        Requires Spotify Premium account.
        """
```

## Configuration

### Environment Variables
```bash
# LLM Provider
LLM_PROVIDER=openai  # or anthropic, etc.
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...

# Embedding Provider
EMBEDDING_PROVIDER=openai
OPENAI_API_KEY=sk-...

# Data Source
TRACK_DATA_SOURCE=csv  # or spotify
CSV_PATH=data/spotify_tracks.csv

# Spotify API (if using spotify data source)
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...

# Backend
PORT=8000
```

## Performance Considerations

- Async/await for all API calls
- Parallel LLM calls where possible
- CSV data loaded once at startup
- Embedding cache for repeated queries
- Progressive fallback prevents empty results
- Tight filtering reduces computation on large datasets
