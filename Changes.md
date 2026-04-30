# FocusForge Component Architecture Refactor

## Component Overview

### Dashboard-Specific Components (`src/components/dashboard/`)
- **DashboardHeader.jsx**: Responsible for rendering the top navigation bar, logo, and user profile information. It is page-specific because it contains the FocusForge branding and layout specific to the dashboard.
- **StatsRow.jsx**: A container component that manages the layout of the statistical overview cards. It acts as a middle layer that passes specific data points to the generic `StatCard` components.
- **AddTaskInput.jsx**: Manages the input field and submission logic for creating new tasks. It receives state and handlers as props to maintain the single source of truth in the parent page.
- **TaskFilterBar.jsx**: Contains the filter buttons (All, Active, Completed) and the search input field. It is dashboard-specific as it directly relates to the task management view.
- **TaskList.jsx**: Responsible for rendering the list of tasks. it handles the empty state UI and iterates through the tasks to render individual `TaskItem` components.

### Shared Components (`src/components/shared/`)
- **StatCard.jsx**: A highly reusable component designed to display a metric with a label, value, and optional subtext or progress bar. It has no knowledge of the dashboard and can be dropped into any part of the application that needs to show statistics.
- **TaskItem.jsx**: Represents a single task row. It is placed in `shared/` because task rows are likely to be reused in other views, such as a mobile dashboard, a simplified list view, or a project details page. It is context-free and receives all data and actions via props.

## Prop Contracts
- **StatCard**: `label` (string), `value` (string/number), `subtext` (string), `color` (string), `progress` (number).
- **TaskItem**: `task` (object), `onToggle` (function), `onDelete` (function).
- **StatsRow**: `totalCount` (number), `completedCount` (number), `progressPercent` (number).
- **AddTaskInput**: `newTask` (string), `setNewTask` (function), `onAddTask` (function).
- **TaskFilterBar**: `filter` (string), `setFilter` (function), `searchQuery` (string), `setSearchQuery` (function).
- **TaskList**: `tasks` (array), `onToggle` (function), `onDelete` (function).

## Decisions and Trade-offs
- **State Ownership**: I chose to keep the state in `DashboardPage.jsx`. This makes the child components "Presentational" (or "Dumb") components, which are easier to test and reuse.
- **Folder Structure**: Separating `dashboard/` and `shared/` clearly communicates the intent of each component to other developers.
- **Scalability**: If the app were 10x larger, I would consider using React Context or a state management library like Redux/Zustand to avoid "prop drilling" if the component tree becomes much deeper. I might also implement a more robust CSS-in-JS solution or TailwindCSS for more consistent styling across components.

## Live URL
[Insert Live URL Here]
