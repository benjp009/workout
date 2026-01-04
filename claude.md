# Workout Tracker Web App - Implementation Plan

## Project Overview
A mobile-first web application for tracking workout progress with calendar integration, exercise database, and GitHub-style progress visualization.

## Tech Stack

### Frontend Framework
- **React** with **TypeScript** - Industry standard, great for mobile-first apps
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS for responsive mobile-first design

### UI Components
- **Shadcn/ui** or **DaisyUI** - Pre-built accessible components
- **React Calendar** - For calendar view
- **Framer Motion** - Smooth animations

### State Management
- **React Context** + **LocalStorage** - Simple for MVP, no backend needed initially
- **IndexedDB** (via Dexie.js) - For offline-first capability

### API Integration
- ExerciseDB API (RapidAPI or direct endpoint)
- 11,000+ exercises with images, videos, and instructions

## Architecture Overview

```
workout-tracker/
├── src/
│   ├── components/
│   │   ├── Calendar/          # Calendar view with workout status
│   │   ├── WorkoutPlan/       # Daily workout list
│   │   ├── ExerciseCard/      # Exercise display with image/video
│   │   ├── ProgressHeatmap/   # GitHub-style progress visualization
│   │   └── TrackingModal/     # Rep tracking interface
│   ├── hooks/                 # Custom React hooks
│   ├── services/              # API calls to ExerciseDB
│   ├── store/                 # State management (Context)
│   ├── types/                 # TypeScript interfaces
│   └── utils/                 # Helper functions
```

## Data Models

### Exercise (from ExerciseDB API)
```typescript
interface Exercise {
  id: string;
  name: string;
  bodyPart: string;
  target: string;
  equipment: string;
  gifUrl: string;
  videoUrl?: string;
  instructions: string[];
}
```

### Workout Plan
```typescript
interface WorkoutPlan {
  id: string;
  date: string; // ISO date
  exercises: PlannedExercise[];
  isCompleted: boolean;
  completedAt?: string;
}

interface PlannedExercise {
  exerciseId: string;
  sets: number;
  reps: number;
  restTime: number; // seconds
  completed: boolean;
  actualSets?: CompletedSet[];
}

interface CompletedSet {
  setNumber: number;
  reps: number;
  restTime: number;
  notes?: string;
}
```

### User Progress
```typescript
interface UserProgress {
  date: string; // ISO date
  status: 'completed' | 'missed' | 'none';
  workoutId?: string;
}
```

## Step-by-Step Implementation Plan

### Phase 1: Project Setup & Foundation
**Day 1**

1. Initialize Vite + React + TypeScript project
   ```bash
   npm create vite@latest workout-tracker -- --template react-ts
   ```

2. Setup Tailwind CSS and UI component library
   - Install Tailwind CSS
   - Install Shadcn/ui or DaisyUI
   - Configure theme colors

3. Configure folder structure
   - Create all folders: components, hooks, services, store, types, utils

4. Setup TypeScript interfaces
   - Exercise (from ExerciseDB API)
   - WorkoutPlan (daily plan structure)
   - UserProgress (tracking data)

### Phase 2: ExerciseDB API Integration
**Day 1-2**

5. Create API service layer for ExerciseDB
   - Setup axios or fetch wrapper
   - Configure API key management (.env)
   - Error handling and retry logic

6. Implement functions to fetch:
   - `getExercises()` - Get all exercises
   - `getExercisesByBodyPart(bodyPart: string)` - Filter by body part
   - `getExerciseById(id: string)` - Get exercise details
   - `getBodyPartList()` - Get available body parts

7. Create exercise search/filter functionality
   - Search by name
   - Filter by body part
   - Filter by equipment

8. Test API integration with sample data
   - Create mock data for development
   - Test all endpoints

### Phase 3: Data Models & Local Storage
**Day 2**

9. Design data structure for:
   - Weekly/monthly workout plans
   - User progress tracking
   - Exercise completion records

10. Implement LocalStorage/IndexedDB persistence
    - Create storage service
    - Implement data migration strategy
    - Setup IndexedDB with Dexie.js

11. Create CRUD operations for workout plans
    - `createWorkoutPlan(date, exercises)`
    - `getWorkoutPlan(date)`
    - `updateWorkoutPlan(id, data)`
    - `deleteWorkoutPlan(id)`
    - `trackExerciseProgress(workoutId, exerciseId, data)`

### Phase 4: Progress Heatmap (Homepage)
**Day 2-3**

12. Build GitHub-style contribution graph component
    - 52 weeks x 7 days grid
    - Responsive for mobile
    - Tooltip on hover

13. Implement color logic:
    - **Green (#22c55e)**: Workout completed
    - **Red (#ef4444)**: Workout missed (planned but not done)
    - **Black/Gray (#374151)**: No workout planned

14. Add tooltip showing workout details on hover
    - Date
    - Number of exercises
    - Completion status

15. Calculate completion statistics
    - Current streak
    - Total workouts completed
    - Completion rate

### Phase 5: Calendar View
**Day 3-4**

16. Integrate calendar component
    - Install react-calendar or build custom
    - Style for mobile-first

17. Display workout indicators on each date
    - Colored dots or badges
    - Multiple workouts per day support

18. Implement date selection to view daily plan
    - Click date → navigate to daily view
    - Show preview on hover

19. Add ability to create/edit workout plans for specific dates
    - Add workout button
    - Edit existing plan
    - Copy from previous day/template

20. Show summary stats
    - Total exercises planned
    - Estimated duration
    - Muscle groups targeted

### Phase 6: Daily Workout View
**Day 4-5**

21. Build workout plan list view for selected day
    - List all exercises
    - Drag-to-reorder support
    - Delete/edit individual exercises

22. Display exercises with:
    - Exercise name
    - Target muscle/body part
    - Planned reps and sets
    - Rest time between sets
    - Thumbnail image from ExerciseDB

23. Implement click to expand for:
    - Full description
    - Video/GIF demonstration
    - Step-by-step instructions
    - Equipment needed

24. Add "Start Workout" flow
    - Sequential exercise progression
    - Active exercise highlighting
    - Progress indicator

### Phase 7: Tracking Interface
**Day 5-6**

25. Create rep tracking modal/view
    - Full-screen on mobile
    - Large touch targets

26. Implement set-by-set tracking:
    - Number input/stepper for completed reps
    - Checkbox for set completion
    - Rest timer between sets (countdown)
    - Notes field for each set (optional)

27. Save progress in real-time
    - Auto-save after each set
    - Persist to storage
    - Offline support

28. Calculate workout completion percentage
    - Sets completed / total sets
    - Visual progress bar

29. Mark workout as complete/incomplete
    - Auto-complete when all exercises done
    - Manual override option
    - Completion timestamp

### Phase 8: Mobile Optimization
**Day 6**

30. Ensure all components are mobile-responsive
    - Test on 320px, 375px, 414px widths
    - Touch-friendly button sizes (min 44px)
    - Proper spacing for thumbs

31. Implement touch gestures
    - Swipe between dates
    - Pull-to-refresh
    - Long-press for options

32. Optimize performance for mobile devices
    - Lazy load images
    - Virtual scrolling for long lists
    - Debounce input handlers

33. Add PWA manifest for "Add to Home Screen"
    - Create manifest.json
    - Add icons (multiple sizes)
    - Setup service worker

34. Test on various mobile screen sizes
    - iOS Safari
    - Chrome Android
    - Firefox Mobile

### Phase 9: Polish & Features
**Day 7**

35. Add workout templates (pre-built plans)
    - Push day
    - Pull day
    - Leg day
    - Full body
    - Custom template creation

36. Implement export/import workout plans
    - Export to JSON
    - Import from JSON
    - Share templates

37. Add statistics dashboard
    - Weekly progress chart
    - Monthly summary
    - Most trained muscle groups
    - Personal records

38. Implement dark mode
    - Toggle in settings
    - Respect system preference
    - Persist user choice

39. Add loading states and error handling
    - Skeleton screens
    - Error boundaries
    - Retry mechanisms
    - Offline indicators

40. User onboarding/tutorial
    - First-time user flow
    - Feature highlights
    - Sample workout plan

## Key Features Breakdown

### 1. Homepage - Progress Heatmap

Visual representation similar to GitHub contributions:
- 52 weeks displayed horizontally
- 7 days per week vertically
- Color coding:
  - Green: Workout completed
  - Red: Workout missed
  - Gray/Black: No workout planned
- Statistics:
  - Current streak
  - Total workouts
  - Completion rate

### 2. Calendar View

Monthly calendar with:
- Workout indicators on each date
- Click to view/edit daily plan
- Quick add workout button
- Navigation between months
- Summary statistics

### 3. Daily Workout View

Detailed view of planned exercises:
- Exercise list with thumbnails
- Sets, reps, rest time
- Click to see full details
- Video/GIF demonstration
- Start workout button

### 4. Tracking Interface

Active workout tracking:
- Set-by-set progress
- Rest timer with audio/vibration
- Rep counter
- Notes for each set
- Progress percentage
- Complete workout action

## Technical Considerations

### 1. API Key Management
- Store ExerciseDB API key in `.env` file
- Never commit API keys to version control
- Consider rate limiting

### 2. Caching Strategy
- Cache exercise data in IndexedDB
- Refresh every 7 days or manually
- Reduce API calls and improve performance

### 3. Offline Support
- Service worker for PWA
- Cache all assets
- Queue API calls when offline
- Sync when back online

### 4. Data Backup
- Auto-export to localStorage
- Manual export to JSON file
- Cloud sync (future feature)

### 5. Performance
- Lazy load images (use Intersection Observer)
- Defer video loading until clicked
- Virtual scrolling for long lists
- Code splitting by route

### 6. Accessibility
- Semantic HTML
- ARIA labels
- Keyboard navigation
- Screen reader support
- High contrast mode

## Questions & Decisions

### API Choice
- **Option 1**: RapidAPI's ExerciseDB (requires API key, rate limits)
- **Option 2**: Open-source version (self-hosted, no limits)
- **Recommendation**: Start with RapidAPI for quick setup

### Backend Planning
- **Current**: Fully client-side with LocalStorage/IndexedDB
- **Future**: Optional backend for:
  - User accounts
  - Cross-device sync
  - Social features
  - Cloud backup

### Workout Planning
- **Manual**: Users create custom plans
- **Templates**: Pre-built workout plans
- **AI**: Future feature for personalized plans

### Custom Exercises
- Allow users to add custom exercises not in ExerciseDB
- Store separately in local database
- Same interface as API exercises

## Development Timeline

- **Day 1**: Project setup, API integration
- **Day 2**: Data models, storage, start heatmap
- **Day 3**: Complete heatmap, start calendar
- **Day 4**: Complete calendar, start daily view
- **Day 5**: Complete daily view, start tracking
- **Day 6**: Complete tracking, mobile optimization
- **Day 7**: Polish, features, testing

**Total: 7-10 days for MVP**

## Testing Strategy

1. **Unit Tests**: Jest + React Testing Library
   - Component testing
   - Hook testing
   - Utility function testing

2. **Integration Tests**
   - User flow testing
   - API integration testing
   - Storage testing

3. **E2E Tests**: Playwright or Cypress
   - Critical user journeys
   - Mobile device testing

4. **Manual Testing**
   - Cross-browser testing
   - Mobile device testing
   - Accessibility testing

## Deployment

1. **Build**: `npm run build`
2. **Host**: Vercel, Netlify, or GitHub Pages
3. **Domain**: Custom domain (optional)
4. **Analytics**: Plausible or Google Analytics (optional)

## Future Enhancements

- User accounts and authentication
- Social features (share workouts, follow friends)
- Progress photos
- Body measurements tracking
- Nutrition tracking integration
- Workout recommendations based on history
- Integration with fitness wearables
- Community workout templates
- Video form checking (AI-powered)
- Voice commands for hands-free tracking

## Resources

- [ExerciseDB API Documentation](https://www.exercisedb.dev/docs)
- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com)
- [Vite Documentation](https://vitejs.dev)
- [TypeScript Documentation](https://www.typescriptlang.org)
- [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
- [PWA Documentation](https://web.dev/progressive-web-apps/)

---

**Last Updated**: January 4, 2026
**Version**: 1.0
