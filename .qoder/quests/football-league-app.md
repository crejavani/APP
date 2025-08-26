# Football League Application Design

## Overview

A comprehensive football league management application for small-scale tournaments featuring 11-12 teams divided into 2 groups, with group stage followed by playoff phase. The application provides real-time match tracking, league standings, and tournament management with a clean, sports-focused interface inspired by Flashscore.

### Key Features
- Tournament structure with group stage and playoff elimination
- Real-time match scores and statistics
- League standings and team performance tracking
- Match scheduling and fixture management
- Mobile-responsive design for accessibility

### Target Users
- League administrators and organizers
- Team managers and coaches
- Players and football enthusiasts
- Spectators and fans

## Technology Stack & Dependencies

### Frontend Framework
- **React 18** with TypeScript for type safety
- **Vite** for fast development and build process
- **React Router v6** for navigation and routing

### UI/UX Libraries
- **Tailwind CSS** for utility-first styling
- **Headless UI** for accessible components
- **React Icons** for consistent iconography
- **Framer Motion** for smooth animations

### State Management
- **Zustand** for lightweight global state management
- **React Query (TanStack Query)** for server state management

### Development Backend
- **JSON Server** for mock REST API
- **Local Storage** for data persistence
- **Mock Socket.io** for simulated real-time updates
- **Static JSON files** for initial data seeding

### Additional Tools
- **date-fns** for date manipulation
- **React Hook Form** for form management
- **Zod** for schema validation

## Component Architecture

### Component Hierarchy

```mermaid
graph TD
    A[App] --> B[Layout]
    B --> C[Header]
    B --> D[Navigation]
    B --> E[Main Content]
    B --> F[Footer]
    
    E --> G[Dashboard]
    E --> H[League Table]
    E --> I[Fixtures]
    E --> J[Match Center]
    E --> K[Teams]
    E --> L[Statistics]
    
    G --> M[LiveMatches]
    G --> N[LeagueStandings]
    G --> O[UpcomingFixtures]
    
    H --> P[GroupStandings]
    H --> Q[PlayoffBracket]
    
    I --> R[MatchCard]
    I --> S[MatchFilter]
    
    J --> T[LiveScore]
    J --> U[MatchTimeline]
    J --> V[TeamLineups]
    
    K --> W[TeamCard]
    K --> X[TeamDetails]
    K --> Y[PlayerRoster]
```

### Core Components

#### Layout Components
- **AppLayout**: Main application wrapper with responsive grid
- **Header**: Tournament branding, navigation, and search
- **Sidebar**: Quick navigation to different sections
- **Footer**: Tournament info and contact details

#### Match Components
- **LiveMatchCard**: Real-time score display with match status
- **MatchTimeline**: Goal events, cards, substitutions timeline
- **FixturesList**: Upcoming and completed matches grid
- **MatchCenter**: Detailed match view with live commentary

#### League Components
- **GroupStandings**: Table showing group positions, points, GD
- **PlayoffBracket**: Tournament bracket visualization
- **LeagueTable**: Combined standings across groups

#### Team Components
- **TeamCard**: Team overview with recent form
- **TeamRoster**: Player list with positions and stats
- **TeamStats**: Performance metrics and achievements

### Component Props & State Management

```typescript
// Match Component Interface
interface MatchProps {
  match: Match;
  isLive?: boolean;
  showDetails?: boolean;
  onMatchSelect?: (matchId: string) => void;
}

// Team Component Interface
interface TeamProps {
  team: Team;
  showStats?: boolean;
  variant?: 'card' | 'row' | 'detailed';
}

// League Table Component Interface
interface LeagueTableProps {
  group?: 'A' | 'B' | 'all';
  phase?: 'group' | 'playoff';
  sortBy?: 'points' | 'goalDifference' | 'goalsFor';
}
```

### State Management Patterns

#### Global State (Zustand)
```typescript
interface AppState {
  currentTournament: Tournament | null;
  liveMatches: Match[];
  selectedMatch: Match | null;
  user: User | null;
  theme: 'light' | 'dark';
}
```

#### Server State (React Query)
- **useMatches()**: Fetch and cache match data
- **useTeams()**: Team information and statistics
- **useStandings()**: League table data
- **useLiveUpdates()**: Real-time match updates

## Routing & Navigation

### Route Structure
```
/                    → Dashboard (Live matches overview)
/fixtures            → All fixtures (past and upcoming)
/league-table        → Group standings and playoff bracket
/teams               → Teams overview
/teams/:teamId       → Team details page
/match/:matchId      → Match center (detailed view)
/statistics          → Tournament statistics
/admin               → Admin panel (protected route)
```

### Navigation Components
- **MainNavigation**: Primary navigation with active states
- **BreadcrumbNavigation**: Context-aware breadcrumbs
- **QuickActions**: Floating action buttons for common tasks

## Data Models & Mock Data Structure

### Core Entities (Mock Data)

#### Tournament Entity
```typescript
interface Tournament {
  id: string;
  name: string;
  season: string;
  startDate: Date;
  endDate: Date;
  teams: Team[];
  groups: Group[];
  currentPhase: 'group' | 'playoff';
  status: 'upcoming' | 'active' | 'completed';
}
```

#### Team Entity
```typescript
interface Team {
  id: string;
  name: string;
  shortName: string;
  logo: string;
  group: 'A' | 'B';
  players: Player[];
  homeVenue: string;
  founded: number;
  coach: string;
}
```

#### Match Entity
```typescript
interface Match {
  id: string;
  homeTeam: Team;
  awayTeam: Team;
  date: Date;
  venue: string;
  phase: 'group' | 'semifinal' | 'final';
  status: 'scheduled' | 'live' | 'completed' | 'postponed';
  score: {
    home: number;
    away: number;
  };
  events: MatchEvent[];
  minute: number;
}
```

#### Player Entity
```typescript
interface Player {
  id: string;
  name: string;
  position: 'GK' | 'DEF' | 'MID' | 'FWD';
  number: number;
  team: Team;
  goals: number;
  assists: number;
  yellowCards: number;
  redCards: number;
}
```

### Initial Data Seeding for Development

```typescript
// src/data/seedData.ts - Initial development data
export const seedData = {
  tournament: {
    id: 'liga-mini-2024',
    name: 'Liga Sepakbola Mini 2024',
    season: '2024',
    startDate: new Date('2024-03-01'),
    endDate: new Date('2024-05-30'),
    currentPhase: 'group',
    status: 'active'
  },
  
  teams: [
    // Group A
    {
      id: 'team-a1',
      name: 'Tim Garuda',
      shortName: 'GAR',
      logo: '/logos/garuda.png',
      group: 'A',
      homeVenue: 'Stadion Utama',
      founded: 2020,
      coach: 'Budi Santoso'
    },
    {
      id: 'team-a2',
      name: 'Elang FC',
      shortName: 'ELA',
      logo: '/logos/elang.png',
      group: 'A',
      homeVenue: 'Lapangan Hijau',
      founded: 2019,
      coach: 'Ahmad Rahman'
    },
    {
      id: 'team-a3',
      name: 'Naga United',
      shortName: 'NAG',
      logo: '/logos/naga.png',
      group: 'A',
      homeVenue: 'Arena Naga',
      founded: 2021,
      coach: 'Sari Indah'
    },
    {
      id: 'team-a4',
      name: 'Harimau FC',
      shortName: 'HAR',
      logo: '/logos/harimau.png',
      group: 'A',
      homeVenue: 'Kandang Harimau',
      founded: 2018,
      coach: 'Joko Widodo'
    },
    {
      id: 'team-a5',
      name: 'Komodo FC',
      shortName: 'KOM',
      logo: '/logos/komodo.png',
      group: 'A',
      homeVenue: 'Pulau Komodo',
      founded: 2022,
      coach: 'Made Wirawan'
    },
    {
      id: 'team-a6',
      name: 'Banteng United',
      shortName: 'BAN',
      logo: '/logos/banteng.png',
      group: 'A',
      homeVenue: 'Stadion Banteng',
      founded: 2020,
      coach: 'Andi Lala'
    },
    
    // Group B
    {
      id: 'team-b1',
      name: 'Singa FC',
      shortName: 'SIN',
      logo: '/logos/singa.png',
      group: 'B',
      homeVenue: 'Den Singa',
      founded: 2019,
      coach: 'Bambang Sutopo'
    },
    {
      id: 'team-b2',
      name: 'Rajawali United',
      shortName: 'RAJ',
      logo: '/logos/rajawali.png',
      group: 'B',
      homeVenue: 'Sarang Rajawali',
      founded: 2021,
      coach: 'Dewi Sartika'
    },
    {
      id: 'team-b3',
      name: 'Gajah FC',
      shortName: 'GAJ',
      logo: '/logos/gajah.png',
      group: 'B',
      homeVenue: 'Taman Gajah',
      founded: 2020,
      coach: 'Rudi Hartono'
    },
    {
      id: 'team-b4',
      name: 'Merak United',
      shortName: 'MER',
      logo: '/logos/merak.png',
      group: 'B',
      homeVenue: 'Istana Merak',
      founded: 2018,
      coach: 'Siti Nurhaliza'
    },
    {
      id: 'team-b5',
      name: 'Kuda Laut FC',
      shortName: 'KUD',
      logo: '/logos/kudalaut.png',
      group: 'B',
      homeVenue: 'Pantai Biru',
      founded: 2022,
      coach: 'Agus Salim'
    }
  ],
  
  sampleMatches: [
    {
      id: 'match-1',
      homeTeam: 'team-a1',
      awayTeam: 'team-a2',
      date: new Date('2024-03-15T15:00:00'),
      venue: 'Stadion Utama',
      phase: 'group',
      status: 'completed',
      score: { home: 2, away: 1 },
      minute: 90
    },
    {
      id: 'match-2',
      homeTeam: 'team-b1',
      awayTeam: 'team-b2',
      date: new Date('2024-03-15T17:00:00'),
      venue: 'Den Singa',
      phase: 'group',
      status: 'live',
      score: { home: 1, away: 0 },
      minute: 67
    },
    {
      id: 'match-3',
      homeTeam: 'team-a3',
      awayTeam: 'team-a4',
      date: new Date('2024-03-16T15:00:00'),
      venue: 'Arena Naga',
      phase: 'group',
      status: 'scheduled',
      score: { home: 0, away: 0 },
      minute: 0
    }
  ],
  
  samplePlayers: [
    // Tim Garuda players
    {
      id: 'player-a1-1',
      name: 'Rian Pratama',
      position: 'GK',
      number: 1,
      teamId: 'team-a1',
      goals: 0,
      assists: 0,
      yellowCards: 1,
      redCards: 0
    },
    {
      id: 'player-a1-2',
      name: 'Dedi Setiawan',
      position: 'DEF',
      number: 2,
      teamId: 'team-a1',
      goals: 1,
      assists: 2,
      yellowCards: 0,
      redCards: 0
    },
    {
      id: 'player-a1-10',
      name: 'Bayu Firmansyah',
      position: 'FWD',
      number: 10,
      teamId: 'team-a1',
      goals: 5,
      assists: 3,
      yellowCards: 1,
      redCards: 0
    }
    // ... more players for each team
  ]
};

// Data initialization function
export function initializeAppData(): void {
  const storage = new LocalStorageService();
  
  // Check if data already exists
  if (!storage.loadTournament()) {
    storage.saveTournament(seedData.tournament);
    storage.saveTeams(seedData.teams);
    storage.saveData('players', seedData.samplePlayers);
    
    // Generate initial fixtures
    const fixtureGenerator = new FixtureGenerator();
    const groupATeams = seedData.teams.filter(t => t.group === 'A');
    const groupBTeams = seedData.teams.filter(t => t.group === 'B');
    
    const groupAFixtures = fixtureGenerator.generateGroupFixtures(groupATeams);
    const groupBFixtures = fixtureGenerator.generateGroupFixtures(groupBTeams);
    
    const allMatches = [...groupAFixtures, ...groupBFixtures, ...seedData.sampleMatches];
    storage.saveMatches(allMatches);
    
    console.log('Development data initialized successfully!');
  }
}
```

```typescript
// Mock Data Files Structure
interface MockDataStore {
  tournament: Tournament;
  teams: Team[];
  matches: Match[];
  players: Player[];
  events: MatchEvent[];
}

// Local Storage Keys
const STORAGE_KEYS = {
  TOURNAMENT: 'football_league_tournament',
  TEAMS: 'football_league_teams',
  MATCHES: 'football_league_matches',
  PLAYERS: 'football_league_players',
  EVENTS: 'football_league_events',
  SETTINGS: 'football_league_settings'
};

// Sample Mock Data Structure
const mockTournament: Tournament = {
  id: 'tournament-2024',
  name: 'Liga Sepakbola Mini 2024',
  season: '2024',
  startDate: new Date('2024-03-01'),
  endDate: new Date('2024-05-30'),
  currentPhase: 'group',
  status: 'active'
};

const mockTeams: Team[] = [
  // Group A Teams
  {
    id: 'team-1',
    name: 'FC Barcelona',
    shortName: 'BAR',
    logo: '/logos/barcelona.png',
    group: 'A',
    homeVenue: 'Camp Nou',
    founded: 1899,
    coach: 'Xavi Hernandez'
  },
  {
    id: 'team-2',
    name: 'Real Madrid',
    shortName: 'RMA',
    logo: '/logos/realmadrid.png',
    group: 'A',
    homeVenue: 'Santiago Bernabeu',
    founded: 1902,
    coach: 'Carlo Ancelotti'
  },
  // ... more teams
];
```

## Business Logic Architecture

### Tournament Management System

#### Group Stage Logic
```mermaid
flowchart TD
    A[Tournament Start] --> B[Generate Group Fixtures]
    B --> C[Round Robin Schedule]
    C --> D[Each Team Plays Others in Group]
    D --> E[Track Points: Win=3, Draw=1, Loss=0]
    E --> F[Calculate Group Standings]
    F --> G{All Group Matches Complete?}
    G -->|No| D
    G -->|Yes| H[Determine Group Winners & Runners-up]
    H --> I[Advance to Playoff Phase]
```

#### Playoff System Logic
```mermaid
flowchart TD
    A[Group Stage Complete] --> B[Semifinal Qualification]
    B --> C[Group A Winner vs Group B Runner-up]
    B --> D[Group B Winner vs Group A Runner-up]
    C --> E[Semifinal 1]
    D --> F[Semifinal 2]
    E --> G{Semifinal 1 Result}
    F --> H{Semifinal 2 Result}
    G --> I[Finalist 1]
    H --> J[Finalist 2]
    I --> K[Final Match]
    J --> K
    K --> L[Tournament Champion]
```

#### Points Calculation System
```typescript
class LeagueCalculator {
  calculateStandings(matches: Match[], teams: Team[]): StandingEntry[] {
    const standings = teams.map(team => ({
      team,
      played: 0,
      won: 0,
      drawn: 0,
      lost: 0,
      goalsFor: 0,
      goalsAgainst: 0,
      goalDifference: 0,
      points: 0
    }));

    matches.forEach(match => {
      if (match.status === 'completed') {
        this.updateTeamStats(standings, match);
      }
    });

    return standings.sort(this.compareTeams);
  }

  private compareTeams(a: StandingEntry, b: StandingEntry): number {
    // 1. Points
    if (a.points !== b.points) return b.points - a.points;
    // 2. Goal difference
    if (a.goalDifference !== b.goalDifference) 
      return b.goalDifference - a.goalDifference;
    // 3. Goals scored
    if (a.goalsFor !== b.goalsFor) return b.goalsFor - a.goalsFor;
    // 4. Head-to-head (if applicable)
    return this.getHeadToHeadResult(a.team, b.team);
  }
}
```

### Match Management System

#### Live Match Updates
```typescript
class MatchEngine {
  updateLiveMatch(matchId: string, event: MatchEvent): void {
    const match = this.getMatch(matchId);
    
    switch (event.type) {
      case 'GOAL':
        this.recordGoal(match, event);
        this.updateScore(match);
        break;
      case 'YELLOW_CARD':
      case 'RED_CARD':
        this.recordCard(match, event);
        break;
      case 'SUBSTITUTION':
        this.recordSubstitution(match, event);
        break;
    }
    
    this.broadcastUpdate(match);
    this.updateStandings();
  }
}
```

### Fixture Generation Algorithm

```typescript
class FixtureGenerator {
  generateGroupFixtures(group: Team[]): Match[] {
    const fixtures: Match[] = [];
    const numTeams = group.length;
    
    // Round-robin algorithm
    for (let round = 0; round < numTeams - 1; round++) {
      for (let match = 0; match < numTeams / 2; match++) {
        const home = (round + match) % (numTeams - 1);
        const away = (numTeams - 1 - match + round) % (numTeams - 1);
        
        if (match === 0) {
          away = numTeams - 1;
        }
        
        fixtures.push(this.createMatch(group[home], group[away], round + 1));
      }
    }
    
    return fixtures;
  }
}
```

## Mock API Integration Layer

### Mock API Service Setup

#### JSON Server Configuration
```json
// db.json - Mock database file
{
  "tournament": {
    "id": "tournament-2024",
    "name": "Liga Sepakbola Mini 2024",
    "season": "2024",
    "startDate": "2024-03-01",
    "endDate": "2024-05-30",
    "currentPhase": "group",
    "status": "active"
  },
  "teams": [
    {
      "id": "team-1",
      "name": "FC Barcelona",
      "shortName": "BAR",
      "logo": "/logos/barcelona.png",
      "group": "A",
      "homeVenue": "Camp Nou",
      "founded": 1899,
      "coach": "Xavi Hernandez"
    }
  ],
  "matches": [],
  "players": [],
  "events": []
}
```

#### Local Storage Service
```typescript
class LocalStorageService {
  private prefix = 'football_league_';
  
  saveData<T>(key: string, data: T): void {
    localStorage.setItem(this.prefix + key, JSON.stringify(data));
  }
  
  loadData<T>(key: string): T | null {
    const item = localStorage.getItem(this.prefix + key);
    return item ? JSON.parse(item) : null;
  }
  
  // Tournament data management
  saveTournament(tournament: Tournament): void {
    this.saveData('tournament', tournament);
  }
  
  loadTournament(): Tournament | null {
    return this.loadData<Tournament>('tournament');
  }
  
  // Teams data management
  saveTeams(teams: Team[]): void {
    this.saveData('teams', teams);
  }
  
  loadTeams(): Team[] {
    return this.loadData<Team[]>('teams') || [];
  }
  
  // Matches data management
  saveMatches(matches: Match[]): void {
    this.saveData('matches', matches);
  }
  
  loadMatches(): Match[] {
    return this.loadData<Match[]>('matches') || [];
  }
}
```

### Mock REST API Endpoints

#### Match Management (Mock)
```typescript
// Mock API Service
class MockMatchAPI {
  private storage = new LocalStorageService();
  
  // GET /api/matches (simulated)
  async getMatches(filters?: MatchFilters): Promise<GetMatchesResponse> {
    const matches = this.storage.loadMatches();
    const filteredMatches = this.applyFilters(matches, filters);
    
    return {
      matches: filteredMatches,
      pagination: { page: 1, total: filteredMatches.length },
      filters: filters || {}
    };
  }
  
  // GET /api/matches/:id (simulated)
  async getMatch(id: string): Promise<GetMatchResponse> {
    const matches = this.storage.loadMatches();
    const match = matches.find(m => m.id === id);
    
    if (!match) throw new Error('Match not found');
    
    const events = this.storage.loadData<MatchEvent[]>('events') || [];
    const matchEvents = events.filter(e => e.matchId === id);
    
    return {
      match,
      events: matchEvents,
      statistics: this.calculateMatchStats(match, matchEvents)
    };
  }
  
  // POST /api/matches/:id/events (simulated)
  async createMatchEvent(matchId: string, event: CreateMatchEventRequest): Promise<Match> {
    const matches = this.storage.loadMatches();
    const matchIndex = matches.findIndex(m => m.id === matchId);
    
    if (matchIndex === -1) throw new Error('Match not found');
    
    const newEvent: MatchEvent = {
      id: `event-${Date.now()}`,
      matchId,
      playerId: event.playerId,
      type: event.type,
      minute: event.minute,
      description: event.description || ''
    };
    
    // Update match score if goal
    if (event.type === 'GOAL') {
      const player = this.getPlayer(event.playerId);
      if (player?.team === matches[matchIndex].homeTeam.id) {
        matches[matchIndex].score.home++;
      } else {
        matches[matchIndex].score.away++;
      }
    }
    
    // Save updated match
    this.storage.saveMatches(matches);
    
    // Save event
    const events = this.storage.loadData<MatchEvent[]>('events') || [];
    events.push(newEvent);
    this.storage.saveData('events', events);
    
    // Simulate real-time update
    this.simulateRealtimeUpdate(matches[matchIndex]);
    
    return matches[matchIndex];
  }
  
  private simulateRealtimeUpdate(match: Match): void {
    // Simulate WebSocket broadcast
    setTimeout(() => {
      window.dispatchEvent(new CustomEvent('match:update', {
        detail: { match }
      }));
    }, 100);
  }
}
```

#### Match Management
```typescript
// GET /api/matches
interface GetMatchesResponse {
  matches: Match[];
  pagination: PaginationInfo;
  filters: FilterOptions;
}

// GET /api/matches/:id
interface GetMatchResponse {
  match: Match;
  events: MatchEvent[];
  statistics: MatchStatistics;
}

// POST /api/matches/:id/events
interface CreateMatchEventRequest {
  type: 'GOAL' | 'CARD' | 'SUBSTITUTION';
  playerId: string;
  minute: number;
  description?: string;
}
```

#### League Management (Mock)
```typescript
class MockLeagueAPI {
  private storage = new LocalStorageService();
  private calculator = new LeagueCalculator();
  
  // GET /api/league/standings (simulated)
  async getStandings(): Promise<GetStandingsResponse> {
    const teams = this.storage.loadTeams();
    const matches = this.storage.loadMatches();
    
    const groupATeams = teams.filter(t => t.group === 'A');
    const groupBTeams = teams.filter(t => t.group === 'B');
    
    const groupAMatches = matches.filter(m => 
      groupATeams.some(t => t.id === m.homeTeam.id || t.id === m.awayTeam.id)
    );
    const groupBMatches = matches.filter(m => 
      groupBTeams.some(t => t.id === m.homeTeam.id || t.id === m.awayTeam.id)
    );
    
    return {
      groupA: this.calculator.calculateStandings(groupAMatches, groupATeams),
      groupB: this.calculator.calculateStandings(groupBMatches, groupBTeams),
      playoff: this.generatePlayoffBracket()
    };
  }
  
  // GET /api/teams (simulated)
  async getTeams(): Promise<GetTeamsResponse> {
    const teams = this.storage.loadTeams();
    
    return {
      teams,
      grouping: {
        groupA: teams.filter(t => t.group === 'A'),
        groupB: teams.filter(t => t.group === 'B')
      }
    };
  }
}
```

### Simulated Real-time Updates

```typescript
// Mock WebSocket Events using CustomEvents
interface MockSocketEvents {
  'match:update': (match: Match) => void;
  'match:goal': (event: GoalEvent) => void;
  'match:card': (event: CardEvent) => void;
  'standings:update': (standings: Standings) => void;
}

class MockSocketManager {
  private listeners: Map<string, Function[]> = new Map();
  
  // Simulate socket.join()
  subscribeToMatch(matchId: string, callback: Function): void {
    const eventName = `match:${matchId}`;
    if (!this.listeners.has(eventName)) {
      this.listeners.set(eventName, []);
    }
    this.listeners.get(eventName)?.push(callback);
  }
  
  // Simulate socket.emit()
  broadcastMatchUpdate(matchId: string, update: MatchUpdate): void {
    const eventName = `match:${matchId}`;
    const callbacks = this.listeners.get(eventName) || [];
    
    callbacks.forEach(callback => {
      setTimeout(() => callback(update), Math.random() * 1000); // Simulate network delay
    });
    
    // Also dispatch DOM event for components
    window.dispatchEvent(new CustomEvent('match:update', {
      detail: { matchId, update }
    }));
  }
  
  // Simulate live match events
  simulateLiveMatch(matchId: string): void {
    const events = ['GOAL', 'YELLOW_CARD', 'SUBSTITUTION'];
    const interval = setInterval(() => {
      const randomEvent = events[Math.floor(Math.random() * events.length)];
      const randomMinute = Math.floor(Math.random() * 90) + 1;
      
      this.broadcastMatchUpdate(matchId, {
        type: randomEvent,
        minute: randomMinute,
        timestamp: new Date()
      });
    }, 30000); // Every 30 seconds
    
    // Stop simulation after 90 minutes
    setTimeout(() => clearInterval(interval), 90 * 60 * 1000);
  }
}

// Usage in React components
function useLiveMatch(matchId: string) {
  const [match, setMatch] = useState<Match | null>(null);
  
  useEffect(() => {
    const handleMatchUpdate = (event: CustomEvent) => {
      if (event.detail.matchId === matchId) {
        setMatch(event.detail.update.match);
      }
    };
    
    window.addEventListener('match:update', handleMatchUpdate as EventListener);
    
    return () => {
      window.removeEventListener('match:update', handleMatchUpdate as EventListener);
    };
  }, [matchId]);
  
  return match;
}
```

## Styling Strategy

### Design System

#### Color Palette
```css
:root {
  /* Primary Colors */
  --color-primary-50: #f0f9ff;
  --color-primary-500: #0ea5e9;
  --color-primary-600: #0284c7;
  --color-primary-700: #0369a1;
  
  /* Semantic Colors */
  --color-success: #10b981;
  --color-warning: #f59e0b;
  --color-error: #ef4444;
  --color-info: #3b82f6;
  
  /* Match Status Colors */
  --color-live: #ef4444;
  --color-finished: #6b7280;
  --color-upcoming: #3b82f6;
  
  /* Team Colors */
  --color-home: #1f2937;
  --color-away: #6b7280;
}
```

#### Typography Scale
```css
.typography {
  /* Headlines */
  --font-size-h1: 2.25rem; /* Tournament title */
  --font-size-h2: 1.875rem; /* Section headers */
  --font-size-h3: 1.5rem; /* Match titles */
  
  /* Body Text */
  --font-size-base: 1rem; /* Regular text */
  --font-size-sm: 0.875rem; /* Secondary info */
  --font-size-xs: 0.75rem; /* Timestamps, metadata */
  
  /* Score Display */
  --font-size-score-large: 3rem; /* Live match scores */
  --font-size-score-medium: 2rem; /* Match card scores */
}
```

### Component Styling Architecture

#### Tailwind Configuration
```javascript
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0f9ff',
          500: '#0ea5e9',
          600: '#0284c7',
          700: '#0369a1',
        },
        match: {
          live: '#ef4444',
          finished: '#6b7280',
          upcoming: '#3b82f6',
        }
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      animation: {
        'pulse-live': 'pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite',
        'slide-in': 'slideIn 0.3s ease-out',
      }
    }
  }
}
```

#### Responsive Design Breakpoints
```css
/* Mobile First Approach */
.container {
  @apply px-4 mx-auto;
  
  @screen sm {
    @apply px-6 max-w-screen-sm;
  }
  
  @screen md {
    @apply px-8 max-w-screen-md;
  }
  
  @screen lg {
    @apply px-12 max-w-screen-lg;
  }
  
  @screen xl {
    @apply px-16 max-w-screen-xl;
  }
}
```

### UI Component Patterns

#### Match Card Styling
```css
.match-card {
  @apply bg-white rounded-lg shadow-sm border border-gray-200 p-4;
  @apply hover:shadow-md transition-shadow duration-200;
  
  &.live {
    @apply border-red-500 bg-red-50;
  }
  
  &.finished {
    @apply bg-gray-50;
  }
}

.score-display {
  @apply text-2xl font-bold text-gray-900;
  
  &.live {
    @apply text-red-600 animate-pulse-live;
  }
}
```

#### League Table Styling
```css
.league-table {
  @apply w-full border-collapse bg-white rounded-lg overflow-hidden shadow;
  
  th {
    @apply bg-gray-50 px-4 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider;
  }
  
  td {
    @apply px-4 py-3 whitespace-nowrap text-sm text-gray-900 border-b border-gray-200;
  }
  
  .position {
    @apply w-8 text-center font-semibold;
    
    &.promotion {
      @apply text-green-600 bg-green-50;
    }
    
    &.playoff {
      @apply text-blue-600 bg-blue-50;
    }
  }
}
```

## Testing Strategy

### Unit Testing Framework

#### Component Testing with React Testing Library
```typescript
// Match Card Component Test
describe('MatchCard Component', () => {
  it('displays live match with pulsing animation', () => {
    const liveMatch = createMockMatch({ status: 'live' });
    render(<MatchCard match={liveMatch} />);
    
    expect(screen.getByText('LIVE')).toBeInTheDocument();
    expect(screen.getByTestId('score-display')).toHaveClass('animate-pulse-live');
  });
  
  it('shows correct score format', () => {
    const match = createMockMatch({ 
      homeScore: 2, 
      awayScore: 1, 
      status: 'completed' 
    });
    render(<MatchCard match={match} />);
    
    expect(screen.getByText('2 - 1')).toBeInTheDocument();
  });
});
```

#### Business Logic Testing
```typescript
// League Calculator Tests
describe('LeagueCalculator', () => {
  let calculator: LeagueCalculator;
  
  beforeEach(() => {
    calculator = new LeagueCalculator();
  });
  
  it('calculates standings correctly', () => {
    const teams = createMockTeams(4);
    const matches = createMockMatches([
      { home: teams[0], away: teams[1], homeScore: 2, awayScore: 1 },
      { home: teams[2], away: teams[3], homeScore: 0, awayScore: 3 }
    ]);
    
    const standings = calculator.calculateStandings(matches, teams);
    
    expect(standings[0].points).toBe(3); // Winner gets 3 points
    expect(standings[0].goalDifference).toBe(1); // 2-1 = +1
  });
  
  it('sorts teams by points then goal difference', () => {
    const teams = createMockTeams(3);
    const matches = createMockMatches([
      { home: teams[0], away: teams[1], homeScore: 1, awayScore: 0 }, // Team A: 3pts, +1
      { home: teams[2], away: teams[0], homeScore: 0, awayScore: 2 }  // Team A: 6pts, +2
    ]);
    
    const standings = calculator.calculateStandings(matches, teams);
    
    expect(standings[0].team.id).toBe(teams[0].id);
    expect(standings[0].points).toBe(6);
  });
});
```

### Integration Testing with Mock Data

#### Mock API Integration Tests
```typescript
describe('Mock Match API Integration', () => {
  let mockAPI: MockMatchAPI;
  let storage: LocalStorageService;
  
  beforeEach(() => {
    // Clear localStorage before each test
    localStorage.clear();
    storage = new LocalStorageService();
    mockAPI = new MockMatchAPI();
    
    // Initialize with test data
    const testMatches = [
      createTestMatch({ id: 'test-match-1', status: 'live' })
    ];
    storage.saveMatches(testMatches);
  });
  
  it('creates match event and updates local storage', async () => {
    const goalEvent = {
      type: 'GOAL' as const,
      playerId: 'player1',
      minute: 45,
      description: 'Header from corner kick'
    };
    
    const updatedMatch = await mockAPI.createMatchEvent('test-match-1', goalEvent);
    
    expect(updatedMatch.score.home).toBe(1);
    
    // Verify local storage was updated
    const savedMatches = storage.loadMatches();
    const savedMatch = savedMatches.find(m => m.id === 'test-match-1');
    expect(savedMatch?.score.home).toBe(1);
    
    // Verify event was saved
    const events = storage.loadData<MatchEvent[]>('events') || [];
    expect(events).toHaveLength(1);
    expect(events[0].type).toBe('GOAL');
  });
  
  it('simulates real-time updates via custom events', async () => {
    const eventListener = jest.fn();
    window.addEventListener('match:update', eventListener);
    
    const goalEvent = {
      type: 'GOAL' as const,
      playerId: 'player1',
      minute: 67
    };
    
    await mockAPI.createMatchEvent('test-match-1', goalEvent);
    
    // Wait for simulated real-time update
    await new Promise(resolve => setTimeout(resolve, 150));
    
    expect(eventListener).toHaveBeenCalledWith(
      expect.objectContaining({
        detail: expect.objectContaining({
          match: expect.objectContaining({
            id: 'test-match-1'
          })
        })
      })
    );
    
    window.removeEventListener('match:update', eventListener);
  });
});

// Mock Data Persistence Tests
describe('LocalStorage Data Persistence', () => {
  let storage: LocalStorageService;
  
  beforeEach(() => {
    localStorage.clear();
    storage = new LocalStorageService();
  });
  
  it('persists tournament data correctly', () => {
    const tournament = seedData.tournament;
    storage.saveTournament(tournament);
    
    const loaded = storage.loadTournament();
    expect(loaded).toEqual(tournament);
  });
  
  it('handles missing data gracefully', () => {
    const teams = storage.loadTeams();
    expect(teams).toEqual([]);
    
    const tournament = storage.loadTournament();
    expect(tournament).toBeNull();
  });
});
```

#### Development Workflow Tests
```typescript
describe('Development Data Initialization', () => {
  beforeEach(() => {
    localStorage.clear();
  });
  
  it('initializes development data when localStorage is empty', () => {
    initializeAppData();
    
    const storage = new LocalStorageService();
    const tournament = storage.loadTournament();
    const teams = storage.loadTeams();
    const matches = storage.loadMatches();
    
    expect(tournament).toBeTruthy();
    expect(tournament?.name).toBe('Liga Sepakbola Mini 2024');
    expect(teams).toHaveLength(11); // 6 in Group A + 5 in Group B
    expect(matches.length).toBeGreaterThan(0);
    
    // Verify group distribution
    const groupA = teams.filter(t => t.group === 'A');
    const groupB = teams.filter(t => t.group === 'B');
    expect(groupA).toHaveLength(6);
    expect(groupB).toHaveLength(5);
  });
  
  it('does not overwrite existing data', () => {
    const storage = new LocalStorageService();
    const customTournament = {
      ...seedData.tournament,
      name: 'Custom Tournament'
    };
    storage.saveTournament(customTournament);
    
    initializeAppData();
    
    const loadedTournament = storage.loadTournament();
    expect(loadedTournament?.name).toBe('Custom Tournament');
  });
});
```

### End-to-End Testing with Mock Data

#### User Flow Tests with Development Data
```typescript
describe('Tournament Management Flow (Development)', () => {
  beforeEach(() => {
    // Reset to clean state
    cy.clearLocalStorage();
    cy.visit('/');
    
    // Initialize development data
    cy.window().then((win) => {
      win.localStorage.clear();
      // Initialize app data will be called automatically by the app
    });
  });
  
  it('displays initial tournament data correctly', () => {
    cy.visit('/');
    
    // Verify tournament title
    cy.contains('Liga Sepakbola Mini 2024').should('be.visible');
    
    // Verify teams are loaded
    cy.get('[data-cy=team-card]').should('have.length.at.least', 10);
    
    // Verify group distribution
    cy.contains('Group A').should('be.visible');
    cy.contains('Group B').should('be.visible');
  });
  
  it('allows viewing and updating live matches', () => {
    cy.visit('/fixtures');
    
    // Find a live match
    cy.get('[data-cy=match-card]').contains('LIVE').first().click();
    
    // Verify match details page
    cy.url().should('include', '/match/');
    cy.get('[data-cy=live-indicator]').should('be.visible');
    cy.get('[data-cy=score-display]').should('be.visible');
    
    // Simulate goal event (in development, this might be a button)
    cy.get('[data-cy=add-goal-btn]').click();
    cy.get('[data-cy=player-select]').select('Bayu Firmansyah');
    cy.get('[data-cy=minute-input]').type('75');
    cy.get('[data-cy=save-event]').click();
    
    // Verify score updated
    cy.get('[data-cy=score-display]').should('contain', '1');
    cy.get('[data-cy=match-events]').should('contain', 'Goal - 75\'');
  });
  
  it('displays league standings with calculated points', () => {
    cy.visit('/league-table');
    
    // Verify group standings tables
    cy.get('[data-cy=group-a-table]').should('be.visible');
    cy.get('[data-cy=group-b-table]').should('be.visible');
    
    // Verify table headers
    cy.contains('Team').should('be.visible');
    cy.contains('Played').should('be.visible');
    cy.contains('Points').should('be.visible');
    cy.contains('GD').should('be.visible');
    
    // Verify team rows
    cy.get('[data-cy=team-row]').should('have.length.at.least', 10);
    
    // Click on a team to view details
    cy.get('[data-cy=team-row]').first().click();
    cy.url().should('include', '/teams/');
  });
  
  it('handles tournament phase progression', () => {
    // This test would simulate completing group stage and moving to playoffs
    cy.visit('/admin'); // Assuming admin panel exists
    
    // Complete remaining group matches
    cy.get('[data-cy=complete-group-stage]').click();
    cy.get('[data-cy=confirm-button]').click();
    
    // Verify playoff bracket generation
    cy.visit('/league-table');
    cy.get('[data-cy=playoff-bracket]').should('be.visible');
    cy.contains('Semifinal').should('be.visible');
    cy.contains('Final').should('be.visible');
  });
});
```

### Performance Testing

#### Load Testing Strategy
```typescript
// Artillery.js load test configuration
module.exports = {
  config: {
    target: 'http://localhost:3000',
    phases: [
      { duration: 60, arrivalRate: 10 }, // Warm up
      { duration: 120, arrivalRate: 50 }, // Peak load
      { duration: 60, arrivalRate: 100 } // Stress test
    ]
  },
  scenarios: [
    {
      name: 'View live matches',
      weight: 40,
      flow: [
        { get: { url: '/api/matches?status=live' } },
        { get: { url: '/api/league/standings' } }
      ]
    },
    {
      name: 'Match details',
      weight: 30,
      flow: [
        { get: { url: '/api/matches/{{ $randomString() }}' } },
        { get: { url: '/api/matches/{{ $randomString() }}/events' } }
      ]
    }
  ]
};
```