``` yaml
openapi: 3.1.0

info:
  title: HandPlay Rehabilitation API
  version: 1.0.0
  description: |
    ## Overview

    **HandPlay** is a web-based hand motor rehabilitation application that uses real-time camera-based
    hand gesture recognition to control arcade game characters. The system tracks hand landmark
    coordinates via the browser's MediaPipe/WebRTC pipeline, maps movement to in-game actions,
    and persists session metrics (session duration, gesture accuracy, movement speed) on the server.
    Progress dashboards surface recovery trends over time.

    This document covers the **backend REST API** consumed by the React frontend.
    All endpoints require a valid JWT Bearer token unless marked `public`.

    ## Key Concepts
    | Term | Definition |
    |------|-----------|
    | **Session** | One continuous play period from game-start to game-end |
    | **Gesture Event** | A single detected hand landmark snapshot with metadata |
    | **Achievement** | A milestone unlocked based on cumulative rehabilitation metrics |
    | **Game** | A selectable arcade mini-game (Snake, Pong, Dodge, etc.) |

  contact:
    name: HandPlay Engineering
    email: dev@handplay.io
    url: https://handplay.io
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT

servers:
  - url: https://api.handplay.io/v1
    description: Production
  - url: https://staging.api.handplay.io/v1
    description: Staging
  - url: http://localhost:4000/v1
    description: Local development

tags:
  - name: Auth
    description: Registration, login, token management
  - name: Games
    description: Arcade game catalogue and configuration
  - name: Sessions
    description: Gameplay session lifecycle and gesture stream ingestion
  - name: Progress
    description: Rehabilitation metrics, trends, and chart data
  - name: Achievements
    description: Milestone tracking and unlocks

security:
  - BearerAuth: []

paths:

  # ─────────────────────────────────────────────
  # AUTH
  # ─────────────────────────────────────────────

  /auth/register:
    post:
      tags: [Auth]
      operationId: registerUser
      summary: Register a new patient account
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterRequest'
            example:
              email: patient@clinic.ua
              password: "SecurePass123!"
              full_name: Ivan Petrenko
              date_of_birth: "1985-03-15"
              affected_hand: right
      responses:
        "201":
          description: Account created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        "409":
          description: Email already registered
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /auth/login:
    post:
      tags: [Auth]
      operationId: loginUser
      summary: Authenticate and receive JWT tokens
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
            example:
              email: patient@clinic.ua
              password: "SecurePass123!"
      responses:
        "200":
          description: Authenticated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        "401":
          description: Invalid credentials
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /auth/refresh:
    post:
      tags: [Auth]
      operationId: refreshToken
      summary: Refresh an expired access token
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [refresh_token]
              properties:
                refresh_token:
                  type: string
      responses:
        "200":
          description: New access token issued
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuthResponse'
        "401":
          description: Refresh token invalid or expired
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /auth/logout:
    post:
      tags: [Auth]
      operationId: logoutUser
      summary: Revoke refresh token
      responses:
        "204":
          description: Logged out

  # ─────────────────────────────────────────────
  # GAMES
  # ─────────────────────────────────────────────

  /games:
    get:
      tags: [Games]
      operationId: listGames
      summary: List all available arcade games
      description: |
        Returns the catalogue of selectable mini-games. Each game declares which
        gesture axes it uses (X, Y, pinch, rotation) and its difficulty tier.
      responses:
        "200":
          description: Game catalogue
          content:
            application/json:
              schema:
                type: object
                properties:
                  games:
                    type: array
                    items:
                      $ref: '#/components/schemas/Game'
              example:
                games:
                  - id: snake-classic
                    name: Snake Classic
                    description: Guide the snake by moving your hand left, right, up, and down.
                    gesture_axes: [x, y]
                    difficulty: easy
                    thumbnail_url: /assets/games/snake.webp
                    rehab_focus: range_of_motion
                  - id: dodge-asteroids
                    name: Dodge Asteroids
                    description: Move your hand to steer the spaceship away from incoming rocks.
                    gesture_axes: [x, y]
                    difficulty: medium
                    thumbnail_url: /assets/games/dodge.webp
                    rehab_focus: speed_and_accuracy
                  - id: pong-solo
                    name: Solo Pong
                    description: Control the paddle with vertical hand movement to keep the ball in play.
                    gesture_axes: [y]
                    difficulty: easy
                    thumbnail_url: /assets/games/pong.webp
                    rehab_focus: precision
                  - id: bubble-pop
                    name: Bubble Pop
                    description: Pinch your fingers to pop bubbles floating across the screen.
                    gesture_axes: [pinch]
                    difficulty: easy
                    thumbnail_url: /assets/games/bubbles.webp
                    rehab_focus: finger_dexterity

  /games/{gameId}:
    get:
      tags: [Games]
      operationId: getGame
      summary: Get details of a single game
      parameters:
        - $ref: '#/components/parameters/gameId'
      responses:
        "200":
          description: Game details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Game'
        "404":
          description: Game not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  # ─────────────────────────────────────────────
  # SESSIONS
  # ─────────────────────────────────────────────

  /sessions:
    post:
      tags: [Sessions]
      operationId: startSession
      summary: Start a new gameplay session
      description: |
        Creates a session record. The client should call this **before** the first
        gesture frame is processed. Returns a `session_id` that must be passed to all
        subsequent gesture and session-end calls.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/StartSessionRequest'
            example:
              game_id: snake-classic
              hand: right
      responses:
        "201":
          description: Session started
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Session'
    get:
      tags: [Sessions]
      operationId: listSessions
      summary: List sessions for the authenticated user
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: per_page
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: game_id
          in: query
          schema:
            type: string
        - name: from
          in: query
          description: ISO 8601 date filter start
          schema:
            type: string
            format: date
        - name: to
          in: query
          description: ISO 8601 date filter end
          schema:
            type: string
            format: date
      responses:
        "200":
          description: Paginated session list
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionList'

  /sessions/{sessionId}:
    get:
      tags: [Sessions]
      operationId: getSession
      summary: Get a single session with full metrics
      parameters:
        - $ref: '#/components/parameters/sessionId'
      responses:
        "200":
          description: Session details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionDetail'
        "404":
          description: Session not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /sessions/{sessionId}/end:
    patch:
      tags: [Sessions]
      operationId: endSession
      summary: End an active session and finalise metrics
      parameters:
        - $ref: '#/components/parameters/sessionId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/EndSessionRequest'
            example:
              score: 4200
              reason: completed
      responses:
        "200":
          description: Session finalised with computed metrics
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SessionDetail'
        "409":
          description: Session is not active
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /sessions/{sessionId}/gestures:
    post:
      tags: [Sessions]
      operationId: ingestGestureEvents
      summary: Batch-ingest gesture landmark events
      description: |
        Called periodically (every ~200 ms) by the frontend to persist raw hand
        landmark data captured from MediaPipe Hands. The server computes
        accuracy and speed deltas server-side.

        **Rate limit:** 30 requests/minute per session.
      parameters:
        - $ref: '#/components/parameters/sessionId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/GestureBatch'
            example:
              events:
                - timestamp_ms: 1711958400123
                  hand_landmarks:
                    wrist: {x: 0.52, y: 0.61, z: -0.02}
                    index_finger_tip: {x: 0.55, y: 0.44, z: -0.05}
                  gesture_type: open_hand
                  confidence: 0.97
      responses:
        "202":
          description: Events accepted for processing
        "422":
          description: Invalid payload
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        "429":
          description: Rate limit exceeded
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  # ─────────────────────────────────────────────
  # PROGRESS
  # ─────────────────────────────────────────────

  /progress/summary:
    get:
      tags: [Progress]
      operationId: getProgressSummary
      summary: Overall rehabilitation progress summary
      description: |
        Returns aggregated metrics across all sessions: total play time,
        average gesture accuracy trend, peak and average movement speed, and
        streak information.
      responses:
        "200":
          description: Progress summary
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProgressSummary'
              example:
                total_sessions: 47
                total_play_time_s: 14820
                current_streak_days: 5
                longest_streak_days: 12
                average_accuracy_pct: 78.4
                average_speed_cm_per_s: 14.2
                improvement_rate_pct: 23.1

  /progress/chart:
    get:
      tags: [Progress]
      operationId: getProgressChart
      summary: Time-series data for progress charts
      description: |
        Returns daily aggregated data points suitable for rendering line or bar
        charts on the dashboard. Supports up to 90-day window.
      parameters:
        - name: metric
          in: query
          required: true
          schema:
            type: string
            enum: [accuracy, speed, session_duration, score]
          description: Which metric to retrieve
        - name: from
          in: query
          required: true
          schema:
            type: string
            format: date
        - name: to
          in: query
          required: true
          schema:
            type: string
            format: date
        - name: game_id
          in: query
          schema:
            type: string
          description: Filter to a specific game (omit for all games)
        - name: granularity
          in: query
          schema:
            type: string
            enum: [day, week]
            default: day
      responses:
        "200":
          description: Chart data series
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ChartData'
              example:
                metric: accuracy
                unit: percent
                series:
                  - date: "2026-03-20"
                    value: 62.1
                  - date: "2026-03-21"
                    value: 65.8
                  - date: "2026-03-22"
                    value: 70.3
                  - date: "2026-03-28"
                    value: 78.9
        "400":
          description: Invalid parameters or date range exceeds 90 days
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /progress/heatmap:
    get:
      tags: [Progress]
      operationId: getSessionHeatmap
      summary: Weekly activity heatmap data
      description: Activity calendar data (similar to GitHub contribution graph).
      parameters:
        - name: year
          in: query
          schema:
            type: integer
            example: 2026
      responses:
        "200":
          description: Heatmap data
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HeatmapData'

  # ─────────────────────────────────────────────
  # ACHIEVEMENTS
  # ─────────────────────────────────────────────

  /achievements:
    get:
      tags: [Achievements]
      operationId: listAchievements
      summary: List all achievements with unlock status
      description: |
        Returns the full achievement catalogue including locked items (with
        progress toward unlock) and already-unlocked milestones.
      responses:
        "200":
          description: Achievement list
          content:
            application/json:
              schema:
                type: object
                properties:
                  achievements:
                    type: array
                    items:
                      $ref: '#/components/schemas/Achievement'
              example:
                achievements:
                  - id: first_session
                    name: First Steps
                    description: Complete your very first game session.
                    icon_url: /assets/achievements/first_steps.svg
                    unlocked: true
                    unlocked_at: "2026-03-01T10:14:00Z"
                    progress_pct: 100
                  - id: accuracy_80
                    name: Steady Hands
                    description: Achieve 80% gesture accuracy in a single session.
                    icon_url: /assets/achievements/steady_hands.svg
                    unlocked: false
                    unlocked_at: null
                    progress_pct: 73
                  - id: streak_7
                    name: Week Warrior
                    description: Play at least one session every day for 7 consecutive days.
                    icon_url: /assets/achievements/week_warrior.svg
                    unlocked: false
                    unlocked_at: null
                    progress_pct: 71

# ─────────────────────────────────────────────────────────
# COMPONENTS
# ─────────────────────────────────────────────────────────

components:

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  parameters:
    sessionId:
      name: sessionId
      in: path
      required: true
      schema:
        type: string
        format: uuid
    gameId:
      name: gameId
      in: path
      required: true
      schema:
        type: string

  schemas:

    # ── Auth ─────────────────────────────────

    RegisterRequest:
      type: object
      required: [email, password, full_name]
      properties:
        email:
          type: string
          format: email
        password:
          type: string
          minLength: 8
        full_name:
          type: string
        date_of_birth:
          type: string
          format: date
        affected_hand:
          type: string
          enum: [left, right, both]
          default: right

    LoginRequest:
      type: object
      required: [email, password]
      properties:
        email:
          type: string
          format: email
        password:
          type: string

    AuthResponse:
      type: object
      properties:
        access_token:
          type: string
        refresh_token:
          type: string
        expires_in:
          type: integer
          description: Seconds until access token expiry
        user:
          $ref: '#/components/schemas/User'

    User:
      type: object
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        full_name:
          type: string
        affected_hand:
          type: string
          enum: [left, right, both]
        created_at:
          type: string
          format: date-time

    # ── Games ────────────────────────────────

    Game:
      type: object
      properties:
        id:
          type: string
          example: snake-classic
        name:
          type: string
        description:
          type: string
        gesture_axes:
          type: array
          items:
            type: string
            enum: [x, y, z, pinch, rotation]
        difficulty:
          type: string
          enum: [easy, medium, hard]
        thumbnail_url:
          type: string
          format: uri
        rehab_focus:
          type: string
          enum: [range_of_motion, speed_and_accuracy, precision, finger_dexterity]

    # ── Sessions ─────────────────────────────

    StartSessionRequest:
      type: object
      required: [game_id]
      properties:
        game_id:
          type: string
        hand:
          type: string
          enum: [left, right]
          default: right

    Session:
      type: object
      properties:
        id:
          type: string
          format: uuid
        game_id:
          type: string
        status:
          type: string
          enum: [active, completed, abandoned]
        started_at:
          type: string
          format: date-time
        hand:
          type: string
          enum: [left, right]

    EndSessionRequest:
      type: object
      required: [score, reason]
      properties:
        score:
          type: integer
          minimum: 0
        reason:
          type: string
          enum: [completed, abandoned, timeout]

    SessionDetail:
      allOf:
        - $ref: '#/components/schemas/Session'
        - type: object
          properties:
            ended_at:
              type: string
              format: date-time
            duration_s:
              type: integer
            score:
              type: integer
            metrics:
              $ref: '#/components/schemas/SessionMetrics'

    SessionMetrics:
      type: object
      properties:
        gesture_accuracy_pct:
          type: number
          format: float
          description: Percentage of frames with high-confidence (≥ 0.90) detections
        average_speed_cm_per_s:
          type: number
          format: float
          description: Mean wrist displacement speed in cm/s
        peak_speed_cm_per_s:
          type: number
          format: float
        range_of_motion_cm:
          type: number
          format: float
          description: Max spatial extent of wrist movement during session
        gesture_event_count:
          type: integer

    SessionList:
      type: object
      properties:
        sessions:
          type: array
          items:
            $ref: '#/components/schemas/SessionDetail'
        total:
          type: integer
        page:
          type: integer
        per_page:
          type: integer

    # ── Gestures ─────────────────────────────

    GestureBatch:
      type: object
      required: [events]
      properties:
        events:
          type: array
          minItems: 1
          maxItems: 50
          items:
            $ref: '#/components/schemas/GestureEvent'

    GestureEvent:
      type: object
      required: [timestamp_ms, hand_landmarks]
      properties:
        timestamp_ms:
          type: integer
          description: Unix epoch milliseconds on the client device
        hand_landmarks:
          type: object
          description: |
            Key-value map of landmark name → normalised {x, y, z} coordinates
            (values 0.0–1.0 relative to camera frame).
          additionalProperties:
            $ref: '#/components/schemas/Landmark'
        gesture_type:
          type: string
          enum: [open_hand, fist, pinch, point, unknown]
        confidence:
          type: number
          format: float
          minimum: 0
          maximum: 1

    Landmark:
      type: object
      required: [x, y]
      properties:
        x:
          type: number
          format: float
          minimum: 0
          maximum: 1
        y:
          type: number
          format: float
          minimum: 0
          maximum: 1
        z:
          type: number
          format: float

    # ── Progress ─────────────────────────────

    ProgressSummary:
      type: object
      properties:
        total_sessions:
          type: integer
        total_play_time_s:
          type: integer
        current_streak_days:
          type: integer
        longest_streak_days:
          type: integer
        average_accuracy_pct:
          type: number
          format: float
        average_speed_cm_per_s:
          type: number
          format: float
        improvement_rate_pct:
          type: number
          format: float
          description: Relative accuracy gain vs. first 5 sessions

    ChartData:
      type: object
      properties:
        metric:
          type: string
        unit:
          type: string
        series:
          type: array
          items:
            type: object
            properties:
              date:
                type: string
                format: date
              value:
                type: number

    HeatmapData:
      type: object
      properties:
        year:
          type: integer
        weeks:
          type: array
          items:
            type: object
            properties:
              week:
                type: integer
              days:
                type: array
                items:
                  type: object
                  properties:
                    date:
                      type: string
                      format: date
                    session_count:
                      type: integer
                    total_duration_s:
                      type: integer

    # ── Achievements ──────────────────────────

    Achievement:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        description:
          type: string
        icon_url:
          type: string
          format: uri
        unlocked:
          type: boolean
        unlocked_at:
          type: string
          format: date-time
          nullable: true
        progress_pct:
          type: integer
          minimum: 0
          maximum: 100

    # ── Errors ───────────────────────────────

    Error:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
          example: INVALID_CREDENTIALS
        message:
          type: string
          example: Email or password is incorrect.
        details:
          type: object
          additionalProperties: true
```