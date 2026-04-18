# Angular Senior Architect Interview Preparation Guide

## How to Use This Demo in Interviews

This guide helps you discuss the demo project effectively during technical interviews.

---

## Interview Question Categories

### 1. Architecture & Design

#### Q: "Walk me through your application architecture"

**Answer Template:**
"I built a project management dashboard using Angular's standalone components architecture. The app is structured into clear layers:

- **Core**: Singleton services, guards, interceptors, and global handlers
- **Features**: Self-contained feature components (dashboard, projects, tasks, team)
- **Shared**: Reusable UI components, pipes, and directives
- **Store**: NgRx state management modules

For state management, I chose NgRx because this application has complex state interactions - real-time updates via WebSocket, optimistic updates, and shared state across multiple components. I use the facade pattern to simplify the component API.

All components use OnPush change detection for performance, and I leverage RxJS extensively for reactive data flow."

**Follow-up Points:**
- Explain why standalone over modules
- Discuss when you'd use services vs NgRx
- Mention separation of concerns

#### Q: "How do you structure your NgRx store?"

**Answer Template:**
"I follow a feature-based structure where each domain has its own slice:

```
store/
  projects/
    index.ts          # State, actions, reducers, selectors
    effects.ts        # Async operations
    facade.ts         # Simplified component API
```

For actions, I use an event-driven approach rather than command-driven. For example, instead of 'loadProjects', I use 'projectsPageOpened' and 'loadProjectsSuccess'. This better represents what actually happened in the system.

The state shape uses EntityAdapter for normalized data:
```typescript
{
  entities: { [id]: project },
  ids: [id1, id2],
  selectedId: null,
  loading: false,
  filters: {...},
  pagination: {...}
}
```

I compose selectors for memoization, and use the facade pattern so components don't need to know about the store structure."

**Code Reference:** `src/app/store/projects/index.ts`

---

### 2. Performance Optimization

#### Q: "How would you optimize a slow component?"

**Answer Template:**
"I follow a systematic approach:

**1. Profile First**
Use Chrome DevTools Performance tab and Angular DevTools to identify bottlenecks.

**2. Common Culprits**
- Change detection running too often
- Large lists without virtual scrolling
- Heavy computations in templates
- Missing trackBy functions
- Subscription leaks

**3. Solutions I've Implemented**

In this demo project, I use several optimization techniques:

**OnPush Change Detection:**
```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})
```
This reduces change detection cycles by 90%+. Component only checks when:
- @Input changes (reference)
- Events fire
- Observables emit (via async pipe)
- Manual markForCheck()

**Virtual Scrolling:**
For the task list with potentially 1000+ items:
```typescript
<cdk-virtual-scroll-viewport itemSize="120">
  <div *cdkVirtualFor="let task of tasks">
```
Only renders visible items.

**TrackBy Functions:**
```typescript
trackByProjectId(index: number, project: Project): string {
  return project.id;
}
```
Prevents unnecessary DOM recreation.

**Pure Pipes:**
For expensive computations, I use pure pipes which memoize results.

**Detaching Change Detection:**
For high-frequency updates like real-time dashboards:
```typescript
constructor(private cdr: ChangeDetectorRef) {
  this.cdr.detach();
}

// Update manually
this.data = newData;
this.cdr.detectChanges();
```

**Code Reference:** `src/app/features/projects/project-list/project-list.component.ts`

#### Q: "Explain OnPush change detection"

**Answer:**
"OnPush is a change detection strategy that significantly improves performance by limiting when Angular checks a component for changes.

**Default Strategy:**
Checks on every:
- Browser event (click, input, etc.)
- Timer/interval
- HTTP response
- Any async operation

In a 100-component app, this means 100 checks per event!

**OnPush Strategy:**
Only checks when:
1. **@Input reference changes** (immutable update)
2. **Events fired from component** (via template)
3. **Observable emits** (via async pipe)
4. **Manual trigger** (markForCheck())

**Requirements:**
- Immutable inputs
- Async pipe for observables
- Event handlers trigger change detection

**Example from my project:**
```typescript
// Parent passes new reference
this.projects = [...this.projects, newProject];

// NOT this (same reference)
this.projects.push(newProject);
```

This gives 90%+ reduction in change detection cycles."

---

### 3. RxJS Patterns

#### Q: "Explain the difference between switchMap, mergeMap, concatMap, and exhaustMap"

**Answer:**
"These are flattening operators that handle different concurrency patterns:

**switchMap** - CANCEL previous, use LATEST
```typescript
searchQuery$.pipe(
  switchMap(query => this.api.search(query))
)
```
Use for: Search typeahead, user navigation
Cancel previous API call when new search starts.

**mergeMap** - Run ALL concurrently
```typescript
userIds$.pipe(
  mergeMap(id => this.api.getUser(id))
)
```
Use for: Independent requests, delete operations
All requests run in parallel.

**concatMap** - QUEUE sequentially
```typescript
actions$.pipe(
  concatMap(action => this.processAction(action))
)
```
Use for: Order matters, create operations
Wait for each to complete before starting next.

**exhaustMap** - IGNORE while pending
```typescript
saveButton$.pipe(
  exhaustMap(() => this.api.save())
)
```
Use for: Preventing double-click, login attempts
Ignore new clicks while request is pending.

**In my project:**
- Load projects: switchMap (user can change filters quickly)
- Create project: concatMap (maintain creation order)
- Delete project: mergeMap (can delete multiple concurrently)
- Save button: exhaustMap (prevent double submission)"

**Code Reference:** `src/app/store/projects/projects.effects.ts`

#### Q: "How do you prevent memory leaks from observables?"

**Answer:**
"I use three approaches:

**1. Async Pipe (Preferred)**
```typescript
// Template
{{ data$ | async }}
```
Automatically subscribes/unsubscribes. No manual cleanup needed.

**2. takeUntilDestroyed (Angular 16+)**
```typescript
private destroyRef = inject(DestroyRef);

this.data$.pipe(
  takeUntilDestroyed(this.destroyRef)
).subscribe();
```

**3. takeUntil Pattern (Legacy)**
```typescript
private destroy$ = new Subject<void>();

this.data$.pipe(
  takeUntil(this.destroy$)
).subscribe();

ngOnDestroy() {
  this.destroy$.next();
  this.destroy$.complete();
}
```

**In my project:**
I primarily use async pipe. For imperative subscriptions (like form changes), I use takeUntilDestroyed."

**Code Reference:** `src/app/features/projects/project-list/project-list.component.ts`

---

### 4. Reactive Forms

#### Q: "How do you handle complex forms with validation?"

**Answer:**
"I use Angular's typed reactive forms with custom validators.

**Example from my project:**

**1. Typed FormGroup**
```typescript
form = this.fb.group({
  personalInfo: this.fb.group({
    firstName: ['', [Validators.required]],
    email: ['', [Validators.required, emailValidator()],
           [uniqueEmailValidator()]] // async
  }),
  addresses: this.fb.array([
    this.createAddressGroup()
  ])
});
```

**2. Custom Sync Validator**
```typescript
export function emailValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const valid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(control.value);
    return valid ? null : { invalidEmail: true };
  };
}
```

**3. Custom Async Validator**
```typescript
export function uniqueEmailValidator(): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    return of(control.value).pipe(
      debounceTime(500),
      switchMap(email => 
        userService.checkEmailExists(email).pipe(
          map(exists => exists ? { emailTaken: true } : null)
        )
      )
    );
  };
}
```

**4. Cross-Field Validation**
```typescript
this.form = this.fb.group({
  password: ['', Validators.required],
  confirmPassword: ['', Validators.required]
}, { validators: passwordMatchValidator() });
```

**5. Sync with Store**
```typescript
this.form.valueChanges.pipe(
  debounceTime(300),
  takeUntilDestroyed(this.destroyRef)
).subscribe(value => {
  this.store.dispatch(formUpdated({ value }));
});
```

**Code Reference:** `CODE_IMPLEMENTATION_GUIDE.md` - Reactive Forms section

---

### 5. Dependency Injection

#### Q: "Explain how DI works in standalone components"

**Answer:**
"In standalone components, DI works hierarchically without NgModules:

**Injection Levels:**

**1. Root (Application-wide)**
```typescript
@Injectable({ providedIn: 'root' })
export class AuthService { }
```
Single instance across entire app.

**2. Route-level**
```typescript
{
  path: 'feature',
  providers: [FeatureService],
  loadComponent: () => import('./feature.component')
}
```
New instance per lazy-loaded route.

**3. Component-level**
```typescript
@Component({
  providers: [WizardStateService]
})
```
New instance per component.

**Using inject() function:**
```typescript
export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);
  return authService.isAuthenticated();
};
```

**Factory Providers:**
```typescript
{
  provide: Logger,
  useFactory: (config: Config) => 
    config.env === 'prod' 
      ? new ProductionLogger() 
      : new DebugLogger(),
  deps: [Config]
}
```

**In my project:**
- AuthService: providedIn root (singleton)
- ProjectsService: providedIn root (singleton)
- Guards/Interceptors: use inject() function"

**Code Reference:** `CODE_IMPLEMENTATION_GUIDE.md` - Dependency Injection section

---

### 6. Real-time & Integration

#### Q: "How do you handle WebSocket integration?"

**Answer:**
"I built a resilient WebSocket service with reconnection logic:

**Key Features:**

**1. Auto-reconnect with exponential backoff**
```typescript
connect(endpoint: string): Observable<Message> {
  return socket$.pipe(
    retryWhen(errors =>
      errors.pipe(
        tap(() => {
          const delay = Math.min(1000 * Math.pow(2, attempt), 30000);
          console.log(`Reconnecting in ${delay}ms`);
        }),
        delayWhen((_, i) => timer(Math.pow(2, i) * 1000))
      )
    )
  );
}
```

**2. Integration with NgRx Effects**
```typescript
webSocketUpdates$ = createEffect(() =>
  this.ws.connect('/projects').pipe(
    map(message => {
      switch (message.type) {
        case 'project.updated':
          return ProjectsActions.projectUpdatedViaWebSocket({
            project: message.data
          });
      }
    })
  )
);
```

**3. Conflict Resolution**
When remote update conflicts with local changes:
```typescript
handleConflict$ = createEffect(() =>
  this.actions$.pipe(
    ofType(ProjectsActions.projectUpdatedViaWebSocket),
    withLatestFrom(this.store.select(selectLocalChanges)),
    filter(([remote, local]) => hasConflict(remote, local)),
    tap(([remote]) => {
      // Show conflict resolution UI
      this.notifications.warn('Conflict detected');
    })
  )
);
```

**Code Reference:** `CODE_IMPLEMENTATION_GUIDE.md` - Integration section

#### Q: "How do you implement optimistic updates?"

**Answer:**
"Optimistic updates immediately update the UI before server confirmation:

**Pattern:**
1. Dispatch optimistic update
2. Update local state immediately
3. Send API request
4. On success: confirm
5. On error: rollback

**Implementation:**
```typescript
// Effect
updateOptimistic$ = createEffect(() =>
  this.actions$.pipe(
    ofType(updateProject),
    tap(({ id, changes }) => {
      // Immediate UI update
      this.store.dispatch(updateOptimistic({ id, changes }));
    }),
    switchMap(({ id, changes }) =>
      this.api.update(id, changes).pipe(
        map(() => updateSuccess({ id, changes })),
        catchError(error => {
          // Rollback on error
          this.store.dispatch(rollback({ id }));
          return of(updateFailure({ error }));
        })
      )
    )
  )
);

// Reducer
on(updateOptimistic, (state, { id, changes }) => 
  adapter.updateOne({ id, changes }, state)
),
on(rollback, (state, { id }) => {
  const original = state.originalValues[id];
  return adapter.updateOne(
    { id, changes: original },
    state
  );
})
```

**Benefits:**
- Instant UI feedback
- Better perceived performance
- Handles offline scenarios

**Code Reference:** `src/app/store/projects/projects.effects.ts`

---

### 7. Testing

#### Q: "How do you test NgRx code?"

**Answer:**
"I test at multiple levels:

**1. Reducer Tests (Pure Functions)**
```typescript
it('should add project on create success', () => {
  const project = { id: '1', name: 'Test' };
  const action = createProjectSuccess({ project });
  const result = reducer(initialState, action);
  
  expect(result.ids).toContain('1');
  expect(result.entities['1']).toEqual(project);
});
```

**2. Selector Tests**
```typescript
it('should filter projects by status', () => {
  const state = {
    ...initialState,
    entities: { '1': activeProject, '2': completedProject },
    filters: { status: ['active'] }
  };
  
  const result = selectFilteredProjects.projector(
    [activeProject, completedProject],
    { status: ['active'] }
  );
  
  expect(result).toEqual([activeProject]);
});
```

**3. Effect Tests (with Marble Diagrams)**
```typescript
it('should return success on API success', () => {
  const action = loadProjects();
  const outcome = loadProjectsSuccess({ projects });
  
  actions$ = hot('-a', { a: action });
  const response = cold('-b|', { b: projects });
  api.getProjects.and.returnValue(response);
  
  const expected = cold('--c', { c: outcome });
  expect(effects.load$).toBeObservable(expected);
});
```

**4. Component Tests (with MockStore)**
```typescript
it('should load projects on init', () => {
  const dispatchSpy = spyOn(store, 'dispatch');
  
  component.ngOnInit();
  
  expect(dispatchSpy).toHaveBeenCalledWith(
    ProjectsActions.projectsPageOpened()
  );
});
```

**Code Reference:** `CODE_IMPLEMENTATION_GUIDE.md` - Testing section

---

## Common Interview Pitfalls to Avoid

### ❌ Don't Say:
- "I just followed the tutorial"
- "NgRx is always better than services"
- "I don't know, I haven't needed it"

### ✅ Do Say:
- "I chose NgRx because..." (explain trade-offs)
- "I measured performance using..." (show methodology)
- "Here's how I would approach that..." (problem-solving)

---

## Project Walkthrough Structure

When asked to present your project:

**1. Overview (2 min)**
- What it does
- Tech stack
- Why you built it

**2. Architecture (3 min)**
- High-level structure
- Key patterns used
- Design decisions

**3. Deep Dive (5 min)**
- Pick 2-3 interesting features
- Explain implementation
- Show code samples

**4. Challenges & Solutions (2 min)**
- Problems faced
- How you solved them
- What you learned

**5. Questions (remainder)**
- Be ready for deep technical questions

---

## Key Talking Points

### Standalone Components
"I chose standalone components because they offer better tree-shaking, simpler testing, and eliminate the NgModule overhead. Each component explicitly declares its dependencies."

### NgRx
"For this project, NgRx made sense because of complex state interactions - real-time updates, optimistic updates, and shared state. For simpler apps, I'd use services."

### Performance
"I use OnPush everywhere, virtual scrolling for long lists, and the async pipe to prevent memory leaks. I've profiled with Chrome DevTools and reduced change detection cycles by 90%."

### TypeScript
"I use strict mode with discriminated unions for type-safe state management and branded types to prevent ID mixing. The API client is fully type-safe."

### RxJS
"I use the right operator for each scenario - switchMap for search, mergeMap for parallel operations, concatMap for sequential operations."

---

## Questions to Ask Them

Show your expertise by asking informed questions:

1. "What state management approach does your team use and why?"
2. "How do you handle real-time data synchronization?"
3. "What's your approach to change detection optimization?"
4. "How do you structure your Angular monorepo?"
5. "What testing strategy do you follow for NgRx code?"

---

## Final Tips

1. **Know Your Code**: Be able to explain every line
2. **Explain Trade-offs**: Show you understand pros/cons
3. **Use Correct Terminology**: "Memoization", not "caching"
4. **Show Problem-Solving**: Not just "what" but "why"
5. **Be Honest**: Say "I don't know but here's how I'd find out"

Good luck with your interview! 🚀
