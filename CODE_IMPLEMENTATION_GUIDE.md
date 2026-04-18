# Angular Architecture - Code Implementation Guide

This guide provides production-ready code examples for all senior Angular architect concepts.

## Table of Contents
1. [Standalone Components Setup](#standalone-setup)
2. [Advanced Routing](#routing-code)
3. [Reactive Forms Patterns](#forms-code)
4. [Dependency Injection](#di-code)
5. [Performance Optimization](#performance-code)
6. [TypeScript Patterns](#typescript-code)
7. [RxJS Patterns](#rxjs-code)
8. [NgRx Implementation](#ngrx-code)
9. [Integration Patterns](#integration-code)

---

## 1. Standalone Components Setup {#standalone-setup}

### Bootstrap Application (main.ts)
```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideAnimations } from '@angular/platform-browser/animations';
import { provideStore } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { appRoutes } from './app/app.routes';
import { authInterceptor } from './app/core/interceptors/auth.interceptor';
import { rootReducer } from './app/store';

bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(appRoutes),
    provideHttpClient(
      withInterceptors([authInterceptor])
    ),
    provideAnimations(),
    provideStore(rootReducer),
    provideEffects(),
    // App-level services
    { provide: 'API_URL', useValue: 'https://api.example.com' }
  ]
}).catch(err => console.error(err));
```

### Standalone Component Structure
```typescript
// user-profile.component.ts
import { Component, OnInit, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule } from '@angular/forms';
import { RouterModule } from '@angular/router';
import { Store } from '@ngrx/store';
import { Observable } from 'rxjs';

import { UserCardComponent } from './user-card/user-card.component';
import { LoadingSpinnerComponent } from '@/shared/ui/loading-spinner.component';
import { UserActions } from '@/store/users/users.actions';
import { selectCurrentUser, selectUserLoading } from '@/store/users/users.selectors';
import { User } from '@/models/user.model';

@Component({
  selector: 'app-user-profile',
  standalone: true,
  imports: [
    CommonModule,
    ReactiveFormsModule,
    RouterModule,
    UserCardComponent,
    LoadingSpinnerComponent
  ],
  templateUrl: './user-profile.component.html',
  styleUrls: ['./user-profile.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserProfileComponent implements OnInit {
  user$: Observable<User | null>;
  loading$: Observable<boolean>;

  constructor(private store: Store) {
    this.user$ = this.store.select(selectCurrentUser);
    this.loading$ = this.store.select(selectUserLoading);
  }

  ngOnInit(): void {
    this.store.dispatch(UserActions.profilePageOpened());
  }

  onEditProfile(): void {
    this.store.dispatch(UserActions.editProfileClicked());
  }
}
```

### Template (user-profile.component.html)
```html
<div class="profile-container">
  @if (loading$ | async) {
    <app-loading-spinner />
  } @else if (user$ | async; as user) {
    <app-user-card 
      [user]="user"
      (edit)="onEditProfile()" />
  } @else {
    <div class="error-state">
      <p>Unable to load profile</p>
    </div>
  }
</div>
```

---

## 2. Advanced Routing {#routing-code}

### App Routes (app.routes.ts)
```typescript
import { Routes } from '@angular/router';
import { authGuard } from './core/guards/auth.guard';
import { roleGuard } from './core/guards/role.guard';
import { unsavedChangesGuard } from './core/guards/unsaved-changes.guard';
import { userResolver } from './core/resolvers/user.resolver';

export const appRoutes: Routes = [
  {
    path: '',
    redirectTo: '/dashboard',
    pathMatch: 'full'
  },
  {
    path: 'dashboard',
    loadComponent: () => 
      import('./features/dashboard/dashboard.component')
        .then(m => m.DashboardComponent),
    canActivate: [authGuard],
    resolve: {
      user: userResolver
    }
  },
  {
    path: 'admin',
    canMatch: [roleGuard(['admin'])], // Prevents route matching
    loadChildren: () => 
      import('./features/admin/admin.routes')
        .then(m => m.adminRoutes)
  },
  {
    path: 'projects',
    loadComponent: () =>
      import('./features/projects/project-list.component')
        .then(m => m.ProjectListComponent),
    children: [
      {
        path: ':id',
        loadComponent: () =>
          import('./features/projects/project-detail.component')
            .then(m => m.ProjectDetailComponent),
        canDeactivate: [unsavedChangesGuard]
      },
      {
        path: ':id/edit',
        loadComponent: () =>
          import('./features/projects/project-edit.component')
            .then(m => m.ProjectEditComponent)
      }
    ]
  },
  {
    path: '**',
    loadComponent: () =>
      import('./features/not-found/not-found.component')
        .then(m => m.NotFoundComponent)
  }
];
```

### Functional Auth Guard
```typescript
// core/guards/auth.guard.ts
import { inject } from '@angular/core';
import { Router, CanActivateFn } from '@angular/router';
import { Store } from '@ngrx/store';
import { map, take } from 'rxjs/operators';
import { selectIsAuthenticated } from '@/store/auth/auth.selectors';

export const authGuard: CanActivateFn = (route, state) => {
  const store = inject(Store);
  const router = inject(Router);

  return store.select(selectIsAuthenticated).pipe(
    take(1),
    map(isAuthenticated => {
      if (isAuthenticated) {
        return true;
      }
      
      // Store return URL for post-login redirect
      return router.createUrlTree(['/login'], {
        queryParams: { returnUrl: state.url }
      });
    })
  );
};
```

### Role-Based Guard
```typescript
// core/guards/role.guard.ts
import { inject } from '@angular/core';
import { CanMatchFn, Router } from '@angular/router';
import { Store } from '@ngrx/store';
import { map, take } from 'rxjs/operators';
import { selectUserRoles } from '@/store/auth/auth.selectors';

export const roleGuard = (allowedRoles: string[]): CanMatchFn => {
  return () => {
    const store = inject(Store);
    const router = inject(Router);

    return store.select(selectUserRoles).pipe(
      take(1),
      map(userRoles => {
        const hasRole = userRoles.some(role => allowedRoles.includes(role));
        return hasRole || router.createUrlTree(['/forbidden']);
      })
    );
  };
};
```

### Unsaved Changes Guard
```typescript
// core/guards/unsaved-changes.guard.ts
import { CanDeactivateFn } from '@angular/router';
import { inject } from '@angular/core';
import { Observable } from 'rxjs';

export interface CanComponentDeactivate {
  canDeactivate: () => Observable<boolean> | Promise<boolean> | boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<CanComponentDeactivate> = 
  (component) => {
    return component.canDeactivate ? 
      component.canDeactivate() :
      true;
  };

// Usage in component
export class ProjectEditComponent implements CanComponentDeactivate {
  form = new FormGroup({...});

  canDeactivate(): boolean {
    if (this.form.dirty) {
      return confirm('You have unsaved changes. Do you really want to leave?');
    }
    return true;
  }
}
```

### Functional Resolver
```typescript
// core/resolvers/user.resolver.ts
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';
import { Store } from '@ngrx/store';
import { filter, take } from 'rxjs/operators';
import { User } from '@/models/user.model';
import { selectCurrentUser } from '@/store/users/users.selectors';
import { UserActions } from '@/store/users/users.actions';

export const userResolver: ResolveFn<User> = (route, state) => {
  const store = inject(Store);
  
  // Dispatch load if needed
  store.dispatch(UserActions.userDataRequested());
  
  // Wait for user to be loaded
  return store.select(selectCurrentUser).pipe(
    filter(user => user !== null),
    take(1)
  );
};
```

### Custom Preloading Strategy
```typescript
// core/strategies/custom-preload.strategy.ts
import { Injectable } from '@angular/core';
import { PreloadingStrategy, Route } from '@angular/router';
import { Observable, of, timer } from 'rxjs';
import { mergeMap } from 'rxjs/operators';

@Injectable({ providedIn: 'root' })
export class CustomPreloadStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    const preloadData = route.data?.['preload'];
    
    if (!preloadData) {
      return of(null);
    }

    if (preloadData === true) {
      // Immediate preload
      return load();
    }

    if (typeof preloadData === 'number') {
      // Delay preload by N milliseconds
      return timer(preloadData).pipe(
        mergeMap(() => load())
      );
    }

    return of(null);
  }
}

// Usage in routes
{
  path: 'analytics',
  loadComponent: () => import('./analytics.component'),
  data: { preload: 2000 } // Preload after 2 seconds
}
```

---

## 3. Reactive Forms Patterns {#forms-code}

### Typed Forms (Angular 14+)
```typescript
// models/user-form.model.ts
import { FormControl, FormGroup, FormArray } from '@angular/forms';

export interface UserFormModel {
  personalInfo: FormGroup<{
    firstName: FormControl<string>;
    lastName: FormControl<string>;
    email: FormControl<string>;
    dateOfBirth: FormControl<Date | null>;
  }>;
  addresses: FormArray<FormGroup<{
    street: FormControl<string>;
    city: FormControl<string>;
    zipCode: FormControl<string>;
    isPrimary: FormControl<boolean>;
  }>>;
  preferences: FormGroup<{
    newsletter: FormControl<boolean>;
    notifications: FormControl<'email' | 'sms' | 'none'>;
  }>;
}

// Type-safe form value extraction
type UserFormValue = {
  personalInfo: {
    firstName: string;
    lastName: string;
    email: string;
    dateOfBirth: Date | null;
  };
  addresses: Array<{
    street: string;
    city: string;
    zipCode: string;
    isPrimary: boolean;
  }>;
  preferences: {
    newsletter: boolean;
    notifications: 'email' | 'sms' | 'none';
  };
};
```

### Complex Form Component
```typescript
// user-form.component.ts
import { Component, OnInit, OnDestroy, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ReactiveFormsModule, FormBuilder, Validators } from '@angular/forms';
import { Store } from '@ngrx/store';
import { Subject } from 'rxjs';
import { takeUntil, debounceTime, distinctUntilChanged } from 'rxjs/operators';
import { UserFormModel } from './models/user-form.model';
import { emailValidator } from './validators/email.validator';
import { uniqueEmailValidator } from './validators/unique-email.validator';

@Component({
  selector: 'app-user-form',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  templateUrl: './user-form.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserFormComponent implements OnInit, OnDestroy {
  private fb = inject(FormBuilder);
  private store = inject(Store);
  private destroy$ = new Subject<void>();

  form = this.fb.group({
    personalInfo: this.fb.group({
      firstName: ['', [Validators.required, Validators.minLength(2)]],
      lastName: ['', [Validators.required, Validators.minLength(2)]],
      email: ['', 
        [Validators.required, emailValidator()],
        [uniqueEmailValidator()] // Async validator
      ],
      dateOfBirth: [null as Date | null, [Validators.required]]
    }),
    addresses: this.fb.array([
      this.createAddressGroup()
    ]),
    preferences: this.fb.group({
      newsletter: [false],
      notifications: ['email' as const]
    })
  });

  ngOnInit(): void {
    // Sync form changes to store (debounced)
    this.form.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      takeUntil(this.destroy$)
    ).subscribe(value => {
      this.store.dispatch(FormActions.formChanged({ value }));
    });

    // Load initial data
    this.store.select(selectUserFormData).pipe(
      takeUntil(this.destroy$)
    ).subscribe(data => {
      if (data) {
        this.form.patchValue(data, { emitEvent: false });
      }
    });
  }

  get addresses() {
    return this.form.controls.addresses;
  }

  addAddress(): void {
    this.addresses.push(this.createAddressGroup());
  }

  removeAddress(index: number): void {
    this.addresses.removeAt(index);
  }

  private createAddressGroup() {
    return this.fb.group({
      street: ['', Validators.required],
      city: ['', Validators.required],
      zipCode: ['', [Validators.required, Validators.pattern(/^\d{5}$/)]],
      isPrimary: [false]
    });
  }

  onSubmit(): void {
    if (this.form.valid) {
      const value = this.form.getRawValue(); // Type-safe!
      this.store.dispatch(FormActions.formSubmitted({ data: value }));
    } else {
      this.markFormGroupTouched(this.form);
    }
  }

  private markFormGroupTouched(formGroup: FormGroup): void {
    Object.values(formGroup.controls).forEach(control => {
      control.markAsTouched();
      if (control instanceof FormGroup) {
        this.markFormGroupTouched(control);
      }
    });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### Custom Async Validator
```typescript
// validators/unique-email.validator.ts
import { AbstractControl, AsyncValidatorFn, ValidationErrors } from '@angular/forms';
import { inject } from '@angular/core';
import { Observable, of } from 'rxjs';
import { map, catchError, debounceTime, switchMap, first } from 'rxjs/operators';
import { UserService } from '@/services/user.service';

export function uniqueEmailValidator(): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) {
      return of(null);
    }

    const userService = inject(UserService);

    return of(control.value).pipe(
      debounceTime(500), // Wait for user to stop typing
      switchMap(email => 
        userService.checkEmailExists(email).pipe(
          map(exists => exists ? { emailTaken: true } : null),
          catchError(() => of(null)) // Ignore errors
        )
      ),
      first()
    );
  };
}
```

### Cross-Field Validator
```typescript
// validators/password-match.validator.ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function passwordMatchValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const password = control.get('password');
    const confirmPassword = control.get('confirmPassword');

    if (!password || !confirmPassword) {
      return null;
    }

    return password.value === confirmPassword.value
      ? null
      : { passwordMismatch: true };
  };
}

// Usage
this.form = this.fb.group({
  password: ['', [Validators.required, Validators.minLength(8)]],
  confirmPassword: ['', Validators.required]
}, { validators: passwordMatchValidator() });
```

### Custom Form Control (ControlValueAccessor)
```typescript
// components/date-range-picker.component.ts
import { Component, forwardRef, OnDestroy } from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR, FormBuilder } from '@angular/forms';
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

export interface DateRange {
  start: Date | null;
  end: Date | null;
}

@Component({
  selector: 'app-date-range-picker',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  template: `
    <div [formGroup]="rangeForm">
      <input type="date" formControlName="start" />
      <input type="date" formControlName="end" />
    </div>
  `,
  providers: [{
    provide: NG_VALUE_ACCESSOR,
    useExisting: forwardRef(() => DateRangePickerComponent),
    multi: true
  }]
})
export class DateRangePickerComponent implements ControlValueAccessor, OnDestroy {
  private destroy$ = new Subject<void>();
  
  rangeForm = this.fb.group({
    start: [null as Date | null],
    end: [null as Date | null]
  });

  private onChange: (value: DateRange) => void = () => {};
  private onTouched: () => void = () => {};

  constructor(private fb: FormBuilder) {
    this.rangeForm.valueChanges.pipe(
      takeUntil(this.destroy$)
    ).subscribe(value => {
      this.onChange(value as DateRange);
      this.onTouched();
    });
  }

  writeValue(value: DateRange): void {
    if (value) {
      this.rangeForm.patchValue(value, { emitEvent: false });
    }
  }

  registerOnChange(fn: (value: DateRange) => void): void {
    this.onChange = fn;
  }

  registerOnTouched(fn: () => void): void {
    this.onTouched = fn;
  }

  setDisabledState(isDisabled: boolean): void {
    isDisabled ? this.rangeForm.disable() : this.rangeForm.enable();
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// Usage
this.form = this.fb.group({
  dateRange: [{ start: null, end: null }]
});
```

---

## 4. Dependency Injection {#di-code}

### Injection Tokens
```typescript
// tokens/config.token.ts
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
  environment: 'development' | 'staging' | 'production';
  features: {
    enableAnalytics: boolean;
    enableBetaFeatures: boolean;
  };
}

export const APP_CONFIG = new InjectionToken<AppConfig>('app.config', {
  providedIn: 'root',
  factory: () => ({
    apiUrl: 'https://api.example.com',
    environment: 'production',
    features: {
      enableAnalytics: true,
      enableBetaFeatures: false
    }
  })
});

// Usage
constructor(@Inject(APP_CONFIG) private config: AppConfig) {
  console.log(this.config.apiUrl);
}
```

### Factory Providers
```typescript
// providers/logger.provider.ts
import { Provider, inject } from '@angular/core';
import { APP_CONFIG, AppConfig } from '@/tokens/config.token';

export interface Logger {
  log(message: string): void;
  error(message: string, error?: any): void;
}

export class ProductionLogger implements Logger {
  log(message: string): void {
    // Send to monitoring service
  }
  error(message: string, error?: any): void {
    // Send to error tracking
  }
}

export class DevelopmentLogger implements Logger {
  log(message: string): void {
    console.log(`[LOG] ${message}`);
  }
  error(message: string, error?: any): void {
    console.error(`[ERROR] ${message}`, error);
  }
}

export const LOGGER_PROVIDER: Provider = {
  provide: 'Logger',
  useFactory: (config: AppConfig) => {
    return config.environment === 'production'
      ? new ProductionLogger()
      : new DevelopmentLogger();
  },
  deps: [APP_CONFIG]
};

// Register in bootstrap
bootstrapApplication(AppComponent, {
  providers: [LOGGER_PROVIDER]
});
```

### Multi-Providers (HTTP Interceptors)
```typescript
// interceptors/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { switchMap, take } from 'rxjs/operators';
import { selectAccessToken } from '@/store/auth/auth.selectors';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const store = inject(Store);

  return store.select(selectAccessToken).pipe(
    take(1),
    switchMap(token => {
      if (token) {
        const authReq = req.clone({
          setHeaders: {
            Authorization: `Bearer ${token}`
          }
        });
        return next(authReq);
      }
      return next(req);
    })
  );
};

// interceptors/error.interceptor.ts
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const store = inject(Store);
  const router = inject(Router);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) {
        store.dispatch(AuthActions.unauthorizedError());
        router.navigate(['/login']);
      }
      return throwError(() => error);
    })
  );
};

// main.ts
provideHttpClient(
  withInterceptors([
    authInterceptor,
    errorInterceptor,
    loggingInterceptor
  ])
)
```

### Hierarchical Injection
```typescript
// Feature-scoped service
@Injectable()
export class FeatureDataService {
  constructor(private http: HttpClient) {}
  
  loadData() {
    return this.http.get('/api/feature-data');
  }
}

// Provided at route level
export const featureRoutes: Routes = [{
  path: 'feature',
  providers: [FeatureDataService], // Scoped to this route
  loadComponent: () => import('./feature.component')
}];

// Component-scoped service
@Component({
  selector: 'app-wizard',
  providers: [WizardStateService], // New instance per component
  template: `...`
})
export class WizardComponent {}
```

### inject() Function Usage
```typescript
// Using inject() in functional context
import { inject } from '@angular/core';

// In guard
export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);
  return authService.isAuthenticated();
};

// In route resolver
export const dataResolver: ResolveFn<Data> = () => {
  const dataService = inject(DataService);
  return dataService.loadData();
};

// In RxJS operator
const retryWithDelay = (delay: number) => {
  return (source: Observable<any>) => {
    const logger = inject(Logger); // ❌ Won't work! inject() must be in injection context
    return source.pipe(
      retry({ count: 3, delay })
    );
  };
};
```

---

## 5. Performance Optimization {#performance-code}

### OnPush Change Detection
```typescript
@Component({
  selector: 'app-user-list',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div *ngFor="let user of users; trackBy: trackByUserId">
      <app-user-card [user]="user" />
    </div>
  `
})
export class UserListComponent {
  @Input() users: User[] = [];

  trackByUserId(index: number, user: User): string {
    return user.id; // Prevents unnecessary re-renders
  }
}
```

### Manual Change Detection Control
```typescript
@Component({
  selector: 'app-real-time-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class RealTimeDashboardComponent implements OnInit, OnDestroy {
  data: DashboardData | null = null;
  private destroy$ = new Subject<void>();

  constructor(
    private wsService: WebSocketService,
    private cdr: ChangeDetectorRef
  ) {}

  ngOnInit(): void {
    // Detach from change detection tree
    this.cdr.detach();

    // Manual control of CD
    this.wsService.connect().pipe(
      takeUntil(this.destroy$),
      // Only update every 100ms max (throttle high-frequency updates)
      throttleTime(100)
    ).subscribe(data => {
      this.data = data;
      this.cdr.detectChanges(); // Trigger CD manually
    });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
    this.cdr.reattach(); // Cleanup
  }
}
```

### Virtual Scrolling (CDK)
```typescript
import { Component } from '@angular/core';
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  selector: 'app-large-list',
  standalone: true,
  imports: [ScrollingModule, CommonModule],
  template: `
    <cdk-virtual-scroll-viewport 
      itemSize="50" 
      class="viewport">
      <div 
        *cdkVirtualFor="let item of items; trackBy: trackById"
        class="item">
        {{ item.name }}
      </div>
    </cdk-virtual-scroll-viewport>
  `,
  styles: [`
    .viewport {
      height: 600px;
      width: 100%;
    }
    .item {
      height: 50px;
    }
  `]
})
export class LargeListComponent {
  items = Array.from({ length: 10000 }, (_, i) => ({
    id: i,
    name: `Item ${i}`
  }));

  trackById(index: number, item: any): number {
    return item.id;
  }
}
```

### Pure Pipes for Expensive Computations
```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'complexCalculation',
  standalone: true,
  pure: true // Memoizes result until input changes
})
export class ComplexCalculationPipe implements PipeTransform {
  transform(data: number[]): number {
    console.log('Pipe executed'); // Will log only when data changes
    return data.reduce((sum, val) => sum + Math.sqrt(val), 0);
  }
}

// Template
{{ numbers | complexCalculation }}
```

### Lazy Loading Images
```typescript
@Component({
  selector: 'app-image-gallery',
  template: `
    <img 
      *ngFor="let image of images"
      [src]="image.thumbnail"
      [attr.data-src]="image.fullSize"
      loading="lazy"
      (load)="onImageLoad($event)" />
  `
})
export class ImageGalleryComponent {
  images = [...];

  onImageLoad(event: Event): void {
    const img = event.target as HTMLImageElement;
    const fullSrc = img.getAttribute('data-src');
    
    if (fullSrc && 'IntersectionObserver' in window) {
      const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            img.src = fullSrc;
            observer.unobserve(img);
          }
        });
      });
      observer.observe(img);
    }
  }
}
```

### Web Worker for Heavy Computation
```typescript
// app/workers/data-processor.worker.ts
/// <reference lib="webworker" />

addEventListener('message', ({ data }) => {
  const result = processLargeDataset(data);
  postMessage(result);
});

function processLargeDataset(data: any[]): any[] {
  // Heavy computation
  return data.map(item => ({
    ...item,
    computed: expensiveCalculation(item)
  }));
}

// component.ts
@Component({...})
export class DataProcessingComponent {
  processData(data: any[]): void {
    if (typeof Worker !== 'undefined') {
      const worker = new Worker(
        new URL('./workers/data-processor.worker', import.meta.url)
      );

      worker.onmessage = ({ data }) => {
        this.processedData = data;
        this.cdr.markForCheck();
      };

      worker.postMessage(data);
    } else {
      // Fallback for browsers without Web Worker support
      this.processedData = this.processInMainThread(data);
    }
  }
}
```

### Route-level Preloading
```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(
      routes,
      withPreloading(PreloadAllModules) // Or custom strategy
    )
  ]
};

// Custom preloading
@Injectable({ providedIn: 'root' })
export class NetworkAwarePreloadStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    const connection = (navigator as any).connection;
    
    if (connection) {
      // Only preload on fast connections
      if (connection.effectiveType === '4g') {
        return load();
      }
    }
    
    return of(null);
  }
}
```

---

## 6. TypeScript Advanced Patterns {#typescript-code}

### Discriminated Unions
```typescript
// models/api-state.model.ts
export type ApiState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };

// Usage in component
state: ApiState<User[]> = { status: 'idle' };

handleState(state: ApiState<User[]>): void {
  switch (state.status) {
    case 'idle':
      // TypeScript knows: state = { status: 'idle' }
      break;
    case 'loading':
      // TypeScript knows: state = { status: 'loading' }
      this.showSpinner();
      break;
    case 'success':
      // TypeScript knows: state = { status: 'success'; data: User[] }
      this.displayUsers(state.data); // Type-safe!
      break;
    case 'error':
      // TypeScript knows: state = { status: 'error'; error: string }
      this.showError(state.error);
      break;
  }
}
```

### Generic Repository Pattern
```typescript
// services/repository.service.ts
export interface Entity {
  id: string;
}

export abstract class Repository<T extends Entity> {
  protected abstract endpoint: string;

  constructor(protected http: HttpClient) {}

  getAll(): Observable<T[]> {
    return this.http.get<T[]>(this.endpoint);
  }

  getById(id: string): Observable<T> {
    return this.http.get<T>(`${this.endpoint}/${id}`);
  }

  create(entity: Omit<T, 'id'>): Observable<T> {
    return this.http.post<T>(this.endpoint, entity);
  }

  update(id: string, entity: Partial<T>): Observable<T> {
    return this.http.patch<T>(`${this.endpoint}/${id}`, entity);
  }

  delete(id: string): Observable<void> {
    return this.http.delete<void>(`${this.endpoint}/${id}`);
  }
}

// Concrete implementation
export interface User extends Entity {
  name: string;
  email: string;
  role: string;
}

@Injectable({ providedIn: 'root' })
export class UserRepository extends Repository<User> {
  protected endpoint = '/api/users';

  // Additional user-specific methods
  getUsersByRole(role: string): Observable<User[]> {
    return this.http.get<User[]>(`${this.endpoint}?role=${role}`);
  }
}
```

### Advanced Type Utilities
```typescript
// types/utility-types.ts

// Extract keys of specific type
type KeysOfType<T, V> = {
  [K in keyof T]: T[K] extends V ? K : never;
}[keyof T];

interface User {
  id: string;
  name: string;
  age: number;
  email: string;
}

type StringKeys = KeysOfType<User, string>; // 'id' | 'name' | 'email'

// Deep Partial
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// Deep Readonly
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P];
};

// Branded Types (prevent mixing)
type Brand<K, T> = K & { __brand: T };

type UserId = Brand<string, 'UserId'>;
type ProductId = Brand<string, 'ProductId'>;

function getUserById(id: UserId): User { ... }
function getProductById(id: ProductId): Product { ... }

const userId = '123' as UserId;
const productId = '456' as ProductId;

getUserById(productId); // ❌ Type error!
```

### Type-safe API Client
```typescript
// services/api-client.service.ts
interface ApiEndpoints {
  '/users': {
    GET: { response: User[] };
    POST: { body: CreateUserDto; response: User };
  };
  '/users/:id': {
    GET: { response: User };
    PATCH: { body: Partial<User>; response: User };
    DELETE: { response: void };
  };
  '/products': {
    GET: { query: { category?: string }; response: Product[] };
  };
}

type HttpMethod = 'GET' | 'POST' | 'PATCH' | 'DELETE';

@Injectable({ providedIn: 'root' })
export class ApiClient {
  constructor(private http: HttpClient) {}

  request<
    Path extends keyof ApiEndpoints,
    Method extends keyof ApiEndpoints[Path] & HttpMethod
  >(
    method: Method,
    path: Path,
    config?: {
      body?: ApiEndpoints[Path][Method] extends { body: infer B } ? B : never;
      query?: ApiEndpoints[Path][Method] extends { query: infer Q } ? Q : never;
    }
  ): Observable<
    ApiEndpoints[Path][Method] extends { response: infer R } ? R : never
  > {
    // Implementation
    return this.http.request(method, path as string, config) as any;
  }
}

// Usage (fully type-safe!)
apiClient.request('GET', '/users'); // Returns Observable<User[]>
apiClient.request('POST', '/users', { 
  body: { name: 'John', email: 'john@example.com' } 
}); // Returns Observable<User>
```

---

## 7. RxJS Advanced Patterns {#rxjs-code}

### Subscription Management
```typescript
// Pattern 1: takeUntil (most common)
export class MyComponent implements OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.dataService.getData()
      .pipe(takeUntil(this.destroy$))
      .subscribe(data => this.data = data);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// Pattern 2: DestroyRef (Angular 16+)
export class MyComponent {
  private destroyRef = inject(DestroyRef);

  ngOnInit(): void {
    this.dataService.getData()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(data => this.data = data);
  }
}

// Pattern 3: Async pipe (preferred)
export class MyComponent {
  data$ = this.dataService.getData();
  
  // Template: {{ data$ | async }}
}
```

### Concurrency Operators Deep Dive
```typescript
// 1. switchMap: Cancel previous, take latest
searchQuery$.pipe(
  debounceTime(300),
  switchMap(query => this.api.search(query)) // Cancels previous search
).subscribe();

// 2. mergeMap: Run all concurrently
userIds$.pipe(
  mergeMap(id => this.api.getUser(id)) // All requests run in parallel
).subscribe();

// 3. concatMap: Queue sequentially
actions$.pipe(
  concatMap(action => this.processAction(action)) // Waits for each to complete
).subscribe();

// 4. exhaustMap: Ignore while pending
saveButton$.pipe(
  exhaustMap(() => this.api.save(data)) // Ignores clicks while saving
).subscribe();
```

### Advanced Error Handling
```typescript
// Retry with exponential backoff
import { retry, timer, mergeMap, throwError } from 'rxjs';

this.http.get('/api/data').pipe(
  retry({
    count: 3,
    delay: (error, retryCount) => {
      if (error.status === 500) {
        const delayMs = Math.pow(2, retryCount) * 1000; // 2s, 4s, 8s
        console.log(`Retry ${retryCount} in ${delayMs}ms`);
        return timer(delayMs);
      }
      return throwError(() => error); // Don't retry on other errors
    }
  }),
  catchError(error => {
    console.error('Final error after retries', error);
    return of(null); // Fallback value
  })
).subscribe();
```

### Complex State Composition
```typescript
// Combine multiple data sources
export class DashboardComponent {
  private refreshTrigger$ = new Subject<void>();

  dashboard$ = combineLatest([
    this.userService.getCurrentUser(),
    this.projectService.getProjects(),
    this.statsService.getStats(),
    this.refreshTrigger$.pipe(startWith(null))
  ]).pipe(
    map(([user, projects, stats]) => ({
      user,
      projects: projects.filter(p => p.ownerId === user.id),
      stats,
      completionRate: this.calculateCompletion(projects)
    })),
    shareReplay(1)
  );

  refresh(): void {
    this.refreshTrigger$.next();
  }
}
```

### Polling with Smart Retry
```typescript
pollStatus$(orderId: string): Observable<OrderStatus> {
  return timer(0, 2000).pipe( // Poll every 2 seconds
    switchMap(() => this.api.getOrderStatus(orderId)),
    retry({
      delay: (error, retryCount) => {
        // Exponential backoff on errors
        return timer(Math.min(1000 * Math.pow(2, retryCount), 30000));
      }
    }),
    takeWhile(status => status !== 'completed', true), // Stop when completed
    distinctUntilChanged((prev, curr) => prev.status === curr.status)
  );
}
```

### Share Replay Pattern
```typescript
export class CacheService {
  private cache$ = new Map<string, Observable<any>>();

  getCachedData<T>(key: string, fetcher: () => Observable<T>): Observable<T> {
    if (!this.cache$.has(key)) {
      this.cache$.set(
        key,
        fetcher().pipe(
          shareReplay({
            bufferSize: 1,
            refCount: true // Unsubscribe when no more subscribers
          })
        )
      );
    }
    return this.cache$.get(key)!;
  }

  clearCache(key?: string): void {
    if (key) {
      this.cache$.delete(key);
    } else {
      this.cache$.clear();
    }
  }
}

// Usage
data$ = this.cache.getCachedData('users', () => this.api.getUsers());
```

---

## 8. NgRx Complete Implementation {#ngrx-code}

### Feature State Structure
```typescript
// store/projects/projects.state.ts
import { EntityState, EntityAdapter, createEntityAdapter } from '@ngrx/entity';

export interface Project {
  id: string;
  name: string;
  description: string;
  status: 'active' | 'completed' | 'archived';
  ownerId: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface ProjectsState extends EntityState<Project> {
  selectedProjectId: string | null;
  loading: boolean;
  error: string | null;
  filters: {
    status: string[];
    searchQuery: string;
  };
  pagination: {
    currentPage: number;
    pageSize: number;
    totalCount: number;
  };
}

export const adapter: EntityAdapter<Project> = createEntityAdapter<Project>({
  selectId: (project) => project.id,
  sortComparer: (a, b) => b.createdAt.getTime() - a.createdAt.getTime()
});

export const initialState: ProjectsState = adapter.getInitialState({
  selectedProjectId: null,
  loading: false,
  error: null,
  filters: {
    status: [],
    searchQuery: ''
  },
  pagination: {
    currentPage: 1,
    pageSize: 20,
    totalCount: 0
  }
});
```

### Actions (Event-Driven Design)
```typescript
// store/projects/projects.actions.ts
import { createActionGroup, emptyProps, props } from '@ngrx/store';
import { Project } from './projects.state';

export const ProjectsActions = createActionGroup({
  source: 'Projects',
  events: {
    // Page Events
    'Projects Page Opened': emptyProps(),
    'Project Detail Page Opened': props<{ projectId: string }>(),
    
    // User Events
    'Create Project Button Clicked': emptyProps(),
    'Project Created': props<{ project: Omit<Project, 'id'> }>(),
    'Project Updated': props<{ projectId: string; changes: Partial<Project> }>(),
    'Project Deleted': props<{ projectId: string }>(),
    'Filter Changed': props<{ filters: { status: string[]; searchQuery: string } }>(),
    
    // API Events
    'Load Projects Success': props<{ projects: Project[]; totalCount: number }>(),
    'Load Projects Failure': props<{ error: string }>(),
    'Create Project Success': props<{ project: Project }>(),
    'Create Project Failure': props<{ error: string }>(),
    'Update Project Success': props<{ project: Project }>(),
    'Update Project Failure': props<{ error: string }>(),
    'Delete Project Success': props<{ projectId: string }>(),
    'Delete Project Failure': props<{ error: string }>(),
    
    // WebSocket Events
    'Project Updated via WebSocket': props<{ project: Project }>(),
    'Project Deleted via WebSocket': props<{ projectId: string }>()
  }
});
```

### Reducer
```typescript
// store/projects/projects.reducer.ts
import { createReducer, on } from '@ngrx/store';
import { ProjectsActions } from './projects.actions';
import { adapter, initialState } from './projects.state';

export const projectsReducer = createReducer(
  initialState,
  
  // Loading states
  on(ProjectsActions.projectsPageOpened, (state) => ({
    ...state,
    loading: true,
    error: null
  })),
  
  on(ProjectsActions.loadProjectsSuccess, (state, { projects, totalCount }) =>
    adapter.setAll(projects, {
      ...state,
      loading: false,
      pagination: {
        ...state.pagination,
        totalCount
      }
    })
  ),
  
  on(ProjectsActions.loadProjectsFailure, (state, { error }) => ({
    ...state,
    loading: false,
    error
  })),
  
  // CRUD operations
  on(ProjectsActions.createProjectSuccess, (state, { project }) =>
    adapter.addOne(project, { ...state, loading: false })
  ),
  
  on(ProjectsActions.updateProjectSuccess, (state, { project }) =>
    adapter.updateOne(
      { id: project.id, changes: project },
      state
    )
  ),
  
  on(ProjectsActions.deleteProjectSuccess, (state, { projectId }) =>
    adapter.removeOne(projectId, state)
  ),
  
  // Real-time updates
  on(ProjectsActions.projectUpdatedViaWebSocket, (state, { project }) =>
    adapter.upsertOne(project, state)
  ),
  
  on(ProjectsActions.projectDeletedViaWebSocket, (state, { projectId }) =>
    adapter.removeOne(projectId, state)
  ),
  
  // Filters
  on(ProjectsActions.filterChanged, (state, { filters }) => ({
    ...state,
    filters,
    pagination: {
      ...state.pagination,
      currentPage: 1 // Reset to first page
    }
  }))
);
```

### Selectors (Memoized Queries)
```typescript
// store/projects/projects.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { ProjectsState, adapter } from './projects.state';

export const selectProjectsState = createFeatureSelector<ProjectsState>('projects');

const { selectAll, selectEntities, selectIds } = adapter.getSelectors();

// Base selectors
export const selectAllProjects = createSelector(
  selectProjectsState,
  selectAll
);

export const selectProjectEntities = createSelector(
  selectProjectsState,
  selectEntities
);

export const selectProjectIds = createSelector(
  selectProjectsState,
  selectIds
);

export const selectProjectsLoading = createSelector(
  selectProjectsState,
  (state) => state.loading
);

export const selectProjectsError = createSelector(
  selectProjectsState,
  (state) => state.error
);

// Composed selectors
export const selectFilteredProjects = createSelector(
  selectAllProjects,
  selectProjectsState,
  (projects, state) => {
    let filtered = projects;
    
    // Filter by status
    if (state.filters.status.length > 0) {
      filtered = filtered.filter(p => 
        state.filters.status.includes(p.status)
      );
    }
    
    // Filter by search query
    if (state.filters.searchQuery) {
      const query = state.filters.searchQuery.toLowerCase();
      filtered = filtered.filter(p =>
        p.name.toLowerCase().includes(query) ||
        p.description.toLowerCase().includes(query)
      );
    }
    
    return filtered;
  }
);

// Parameterized selector
export const selectProjectById = (projectId: string) =>
  createSelector(
    selectProjectEntities,
    (entities) => entities[projectId] ?? null
  );

// Complex aggregation
export const selectProjectStatistics = createSelector(
  selectAllProjects,
  (projects) => ({
    total: projects.length,
    active: projects.filter(p => p.status === 'active').length,
    completed: projects.filter(p => p.status === 'completed').length,
    archived: projects.filter(p => p.status === 'archived').length,
    completionRate: projects.length > 0
      ? (projects.filter(p => p.status === 'completed').length / projects.length) * 100
      : 0
  })
);

// ViewModel selector (combines multiple sources)
export const selectProjectsViewModel = createSelector(
  selectFilteredProjects,
  selectProjectsLoading,
  selectProjectsError,
  selectProjectStatistics,
  (projects, loading, error, stats) => ({
    projects,
    loading,
    error,
    stats,
    hasProjects: projects.length > 0
  })
);
```

### Effects (Side Effects & Async)
```typescript
// store/projects/projects.effects.ts
import { Injectable, inject } from '@angular/core';
import { Router } from '@angular/router';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { Store } from '@ngrx/store';
import { of, merge } from 'rxjs';
import {
  map,
  catchError,
  switchMap,
  mergeMap,
  concatMap,
  tap,
  withLatestFrom,
  debounceTime,
  distinctUntilChanged
} from 'rxjs/operators';

import { ProjectsActions } from './projects.actions';
import { ProjectApiService } from '@/services/project-api.service';
import { WebSocketService } from '@/services/websocket.service';
import { NotificationService } from '@/services/notification.service';
import { selectProjectsState } from './projects.selectors';

@Injectable()
export class ProjectsEffects {
  private actions$ = inject(Actions);
  private store = inject(Store);
  private api = inject(ProjectApiService);
  private ws = inject(WebSocketService);
  private router = inject(Router);
  private notifications = inject(NotificationService);

  // Load projects when page opens
  loadProjects$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProjectsActions.projectsPageOpened),
      withLatestFrom(this.store.select(selectProjectsState)),
      switchMap(([_, state]) =>
        this.api.getProjects({
          page: state.pagination.currentPage,
          pageSize: state.pagination.pageSize,
          filters: state.filters
        }).pipe(
          map(response => ProjectsActions.loadProjectsSuccess({
            projects: response.projects,
            totalCount: response.totalCount
          })),
          catchError(error => of(ProjectsActions.loadProjectsFailure({
            error: error.message
          })))
        )
      )
    )
  );

  // Reload projects when filters change
  reloadOnFilterChange$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProjectsActions.filterChanged),
      debounceTime(300), // Debounce rapid filter changes
      map(() => ProjectsActions.projectsPageOpened())
    )
  );

  // Create project
  createProject$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProjectsActions.projectCreated),
      concatMap(({ project }) => // Queue sequential creates
        this.api.createProject(project).pipe(
          map(created => ProjectsActions.createProjectSuccess({ project: created })),
          catchError(error => of(ProjectsActions.createProjectFailure({
            error: error.message
          })))
        )
      )
    )
  );

  // Update project (optimistic)
  updateProject$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProjectsActions.projectUpdated),
      concatMap(({ projectId, changes }) =>
        this.api.updateProject(projectId, changes).pipe(
          map(updated => ProjectsActions.updateProjectSuccess({ project: updated })),
          catchError(error => {
            // Rollback optimistic update
            return of(ProjectsActions.updateProjectFailure({ error: error.message }));
          })
        )
      )
    )
  );

  // Delete project
  deleteProject$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProjectsActions.projectDeleted),
      mergeMap(({ projectId }) => // Can delete multiple concurrently
        this.api.deleteProject(projectId).pipe(
          map(() => ProjectsActions.deleteProjectSuccess({ projectId })),
          catchError(error => of(ProjectsActions.deleteProjectFailure({
            error: error.message
          })))
        )
      )
    )
  );

  // Navigate after create
  navigateAfterCreate$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProjectsActions.createProjectSuccess),
      tap(({ project }) => {
        this.router.navigate(['/projects', project.id]);
      })
    ),
    { dispatch: false }
  );

  // Show notifications
  showSuccessNotification$ = createEffect(() =>
    this.actions$.pipe(
      ofType(
        ProjectsActions.createProjectSuccess,
        ProjectsActions.updateProjectSuccess,
        ProjectsActions.deleteProjectSuccess
      ),
      tap(() => {
        this.notifications.success('Operation completed successfully');
      })
    ),
    { dispatch: false }
  );

  showErrorNotification$ = createEffect(() =>
    this.actions$.pipe(
      ofType(
        ProjectsActions.loadProjectsFailure,
        ProjectsActions.createProjectFailure,
        ProjectsActions.updateProjectFailure,
        ProjectsActions.deleteProjectFailure
      ),
      tap(({ error }) => {
        this.notifications.error(error);
      })
    ),
    { dispatch: false }
  );

  // WebSocket real-time updates
  webSocketUpdates$ = createEffect(() =>
    this.ws.connect('/projects').pipe(
      map(message => {
        switch (message.type) {
          case 'project.updated':
            return ProjectsActions.projectUpdatedViaWebSocket({
              project: message.data
            });
          case 'project.deleted':
            return ProjectsActions.projectDeletedViaWebSocket({
              projectId: message.data.id
            });
          default:
            return { type: 'NOOP' };
        }
      })
    )
  );
}
```

### Facade Pattern (Optional Abstraction)
```typescript
// store/projects/projects.facade.ts
import { Injectable, inject } from '@angular/core';
import { Store } from '@ngrx/store';
import { Project } from './projects.state';
import { ProjectsActions } from './projects.actions';
import {
  selectAllProjects,
  selectFilteredProjects,
  selectProjectsLoading,
  selectProjectById,
  selectProjectsViewModel
} from './projects.selectors';

/**
 * Facade provides a simplified API for components
 * Hides NgRx complexity from presentation layer
 */
@Injectable({ providedIn: 'root' })
export class ProjectsFacade {
  private store = inject(Store);

  // Observables
  allProjects$ = this.store.select(selectAllProjects);
  filteredProjects$ = this.store.select(selectFilteredProjects);
  loading$ = this.store.select(selectProjectsLoading);
  viewModel$ = this.store.select(selectProjectsViewModel);

  // Methods
  loadProjects(): void {
    this.store.dispatch(ProjectsActions.projectsPageOpened());
  }

  getProjectById(id: string) {
    return this.store.select(selectProjectById(id));
  }

  createProject(project: Omit<Project, 'id'>): void {
    this.store.dispatch(ProjectsActions.projectCreated({ project }));
  }

  updateProject(projectId: string, changes: Partial<Project>): void {
    this.store.dispatch(ProjectsActions.projectUpdated({ projectId, changes }));
  }

  deleteProject(projectId: string): void {
    this.store.dispatch(ProjectsActions.projectDeleted({ projectId }));
  }

  setFilters(filters: { status: string[]; searchQuery: string }): void {
    this.store.dispatch(ProjectsActions.filterChanged({ filters }));
  }
}

// Component usage
@Component({...})
export class ProjectsComponent {
  facade = inject(ProjectsFacade);
  
  vm$ = this.facade.viewModel$;

  ngOnInit(): void {
    this.facade.loadProjects();
  }

  onCreate(project: Omit<Project, 'id'>): void {
    this.facade.createProject(project);
  }
}
```

---

## 9. Integration & Error Handling {#integration-code}

### HTTP Interceptor with Token Refresh
```typescript
// interceptors/auth.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { Store } from '@ngrx/store';
import { catchError, switchMap, throwError, take, filter } from 'rxjs';
import { AuthService } from '@/services/auth.service';
import { selectAccessToken, selectRefreshToken } from '@/store/auth/auth.selectors';
import { AuthActions } from '@/store/auth/auth.actions';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const store = inject(Store);
  const authService = inject(AuthService);
  const router = inject(Router);

  // Skip auth header for public endpoints
  if (req.url.includes('/public/') || req.url.includes('/auth/login')) {
    return next(req);
  }

  return store.select(selectAccessToken).pipe(
    take(1),
    switchMap(token => {
      // Add token to request
      const authReq = token
        ? req.clone({
            setHeaders: { Authorization: `Bearer ${token}` }
          })
        : req;

      return next(authReq).pipe(
        catchError((error: HttpErrorResponse) => {
          if (error.status === 401) {
            // Token expired, try refresh
            return store.select(selectRefreshToken).pipe(
              take(1),
              switchMap(refreshToken => {
                if (!refreshToken) {
                  // No refresh token, redirect to login
                  router.navigate(['/login']);
                  return throwError(() => error);
                }

                // Attempt token refresh
                return authService.refreshToken(refreshToken).pipe(
                  switchMap(newTokens => {
                    store.dispatch(AuthActions.tokenRefreshed({ tokens: newTokens }));
                    
                    // Retry original request with new token
                    const retryReq = req.clone({
                      setHeaders: { Authorization: `Bearer ${newTokens.accessToken}` }
                    });
                    return next(retryReq);
                  }),
                  catchError(refreshError => {
                    // Refresh failed, logout
                    store.dispatch(AuthActions.logoutRequired());
                    router.navigate(['/login']);
                    return throwError(() => refreshError);
                  })
                );
              })
            );
          }

          return throwError(() => error);
        })
      );
    })
  );
};
```

### WebSocket Service with Reconnection
```typescript
// services/websocket.service.ts
import { Injectable } from '@angular/core';
import { webSocket, WebSocketSubject } from 'rxjs/webSocket';
import { Observable, Subject, timer } from 'rxjs';
import {
  retryWhen,
  tap,
  delayWhen,
  shareReplay,
  takeUntil
} from 'rxjs/operators';

export interface WebSocketMessage {
  type: string;
  data: any;
  timestamp: number;
}

@Injectable({ providedIn: 'root' })
export class WebSocketService {
  private connections = new Map<string, WebSocketSubject<WebSocketMessage>>();
  private reconnectAttempts = new Map<string, number>();
  private maxReconnectAttempts = 5;

  connect(endpoint: string): Observable<WebSocketMessage> {
    if (this.connections.has(endpoint)) {
      return this.connections.get(endpoint)!.asObservable();
    }

    const wsUrl = `wss://api.example.com${endpoint}`;
    const socket$ = webSocket<WebSocketMessage>({
      url: wsUrl,
      openObserver: {
        next: () => {
          console.log(`WebSocket connected: ${endpoint}`);
          this.reconnectAttempts.set(endpoint, 0);
        }
      },
      closeObserver: {
        next: () => {
          console.log(`WebSocket closed: ${endpoint}`);
          this.connections.delete(endpoint);
        }
      }
    });

    const retrying$ = socket$.pipe(
      retryWhen(errors =>
        errors.pipe(
          tap(error => {
            const attempts = this.reconnectAttempts.get(endpoint) || 0;
            console.error(`WebSocket error (attempt ${attempts}):`, error);
            
            if (attempts >= this.maxReconnectAttempts) {
              throw new Error('Max reconnection attempts reached');
            }
            
            this.reconnectAttempts.set(endpoint, attempts + 1);
          }),
          delayWhen((_, index) => {
            const delay = Math.min(1000 * Math.pow(2, index), 30000);
            console.log(`Reconnecting in ${delay}ms...`);
            return timer(delay);
          })
        )
      ),
      shareReplay(1)
    );

    this.connections.set(endpoint, socket$);
    return retrying$;
  }

  send(endpoint: string, message: WebSocketMessage): void {
    const socket = this.connections.get(endpoint);
    if (socket) {
      socket.next(message);
    } else {
      console.error(`No connection for endpoint: ${endpoint}`);
    }
  }

  disconnect(endpoint: string): void {
    const socket = this.connections.get(endpoint);
    if (socket) {
      socket.complete();
      this.connections.delete(endpoint);
      this.reconnectAttempts.delete(endpoint);
    }
  }

  disconnectAll(): void {
    this.connections.forEach((socket, endpoint) => {
      socket.complete();
    });
    this.connections.clear();
    this.reconnectAttempts.clear();
  }
}
```

### Global Error Handler
```typescript
// core/handlers/global-error.handler.ts
import { ErrorHandler, Injectable, inject } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { Router } from '@angular/router';
import { Store } from '@ngrx/store';
import { ErrorActions } from '@/store/error/error.actions';

export interface AppError {
  type: 'network' | 'validation' | 'authorization' | 'business' | 'unknown';
  message: string;
  details?: any;
  timestamp: Date;
}

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  private store = inject(Store);
  private router = inject(Router);

  handleError(error: Error | HttpErrorResponse): void {
    const appError = this.normalizeError(error);
    
    // Log to monitoring service (e.g., Sentry)
    console.error('Global error caught:', appError);
    
    // Dispatch to store for UI handling
    this.store.dispatch(ErrorActions.errorOccurred({ error: appError }));

    // Handle specific error types
    switch (appError.type) {
      case 'authorization':
        this.router.navigate(['/login']);
        break;
      case 'network':
        // Show network error banner
        break;
      default:
        // Show generic error toast
        break;
    }
  }

  private normalizeError(error: Error | HttpErrorResponse): AppError {
    const timestamp = new Date();

    if (error instanceof HttpErrorResponse) {
      switch (error.status) {
        case 0:
          return {
            type: 'network',
            message: 'Network error. Please check your connection.',
            timestamp
          };
        case 401:
          return {
            type: 'authorization',
            message: 'Your session has expired. Please log in again.',
            timestamp
          };
        case 403:
          return {
            type: 'authorization',
            message: 'You do not have permission to perform this action.',
            timestamp
          };
        case 422:
          return {
            type: 'validation',
            message: 'Invalid data submitted.',
            details: error.error,
            timestamp
          };
        case 500:
        case 502:
        case 503:
          return {
            type: 'network',
            message: 'Server error. Please try again later.',
            timestamp
          };
        default:
          return {
            type: 'business',
            message: error.error?.message || 'An error occurred.',
            details: error.error,
            timestamp
          };
      }
    }

    return {
      type: 'unknown',
      message: error.message || 'An unexpected error occurred.',
      details: error,
      timestamp
    };
  }
}

// Register in bootstrap
bootstrapApplication(AppComponent, {
  providers: [
    { provide: ErrorHandler, useClass: GlobalErrorHandler }
  ]
});
```

### Optimistic Update Pattern
```typescript
// effects/optimistic-updates.effect.ts
updateTaskOptimistic$ = createEffect(() =>
  this.actions$.pipe(
    ofType(TaskActions.taskUpdated),
    // Immediately update UI (optimistic)
    tap(({ taskId, changes }) => {
      this.store.dispatch(TaskActions.taskUpdatedLocally({ taskId, changes }));
    }),
    // Send to server
    mergeMap(({ taskId, changes }) =>
      this.api.updateTask(taskId, changes).pipe(
        map(updated => TaskActions.taskUpdateConfirmed({ task: updated })),
        catchError(error => {
          // Rollback optimistic update
          return of(
            TaskActions.taskUpdateFailed({ taskId, error: error.message }),
            TaskActions.taskRollbackRequested({ taskId })
          );
        })
      )
    )
  )
);

// In reducer
on(TaskActions.taskUpdatedLocally, (state, { taskId, changes }) =>
  adapter.updateOne(
    { id: taskId, changes },
    { ...state, optimisticUpdates: [...state.optimisticUpdates, taskId] }
  )
),

on(TaskActions.taskUpdateConfirmed, (state, { task }) =>
  adapter.updateOne(
    { id: task.id, changes: task },
    { 
      ...state, 
      optimisticUpdates: state.optimisticUpdates.filter(id => id !== task.id)
    }
  )
),

on(TaskActions.taskRollbackRequested, (state, { taskId }) => {
  const original = state.originalValues[taskId];
  return original
    ? adapter.updateOne(
        { id: taskId, changes: original },
        {
          ...state,
          optimisticUpdates: state.optimisticUpdates.filter(id => id !== taskId)
        }
      )
    : state;
})
```

---

## 10. Testing Examples

### Component Testing
```typescript
// components/user-profile.component.spec.ts
describe('UserProfileComponent', () => {
  let component: UserProfileComponent;
  let fixture: ComponentFixture<UserProfileComponent>;
  let store: MockStore;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [UserProfileComponent],
      providers: [
        provideMockStore({
          initialState: {
            users: {
              entities: {},
              ids: [],
              selectedId: null,
              loading: false,
              error: null
            }
          }
        })
      ]
    }).compileComponents();

    store = TestBed.inject(MockStore);
    fixture = TestBed.createComponent(UserProfileComponent);
    component = fixture.componentInstance;
  });

  it('should dispatch profilePageOpened on init', () => {
    const dispatchSpy = spyOn(store, 'dispatch');
    
    component.ngOnInit();
    
    expect(dispatchSpy).toHaveBeenCalledWith(
      UserActions.profilePageOpened()
    );
  });

  it('should display user data when loaded', () => {
    const mockUser = { id: '1', name: 'John Doe', email: 'john@example.com' };
    store.overrideSelector(selectCurrentUser, mockUser);
    store.refreshState();
    fixture.detectChanges();

    const compiled = fixture.nativeElement;
    expect(compiled.textContent).toContain('John Doe');
  });
});
```

### Effect Testing
```typescript
// effects/projects.effects.spec.ts
describe('ProjectsEffects', () => {
  let actions$: Observable<Action>;
  let effects: ProjectsEffects;
  let apiService: jasmine.SpyObj<ProjectApiService>;

  beforeEach(() => {
    const apiSpy = jasmine.createSpyObj('ProjectApiService', ['getProjects']);

    TestBed.configureTestingModule({
      providers: [
        ProjectsEffects,
        provideMockActions(() => actions$),
        { provide: ProjectApiService, useValue: apiSpy }
      ]
    });

    effects = TestBed.inject(ProjectsEffects);
    apiService = TestBed.inject(ProjectApiService) as jasmine.SpyObj<ProjectApiService>;
  });

  it('should return loadProjectsSuccess on successful API call', () => {
    const projects = [{ id: '1', name: 'Project 1' }];
    const action = ProjectsActions.projectsPageOpened();
    const outcome = ProjectsActions.loadProjectsSuccess({
      projects,
      totalCount: 1
    });

    actions$ = hot('-a', { a: action });
    const response = cold('-b|', { b: { projects, totalCount: 1 } });
    apiService.getProjects.and.returnValue(response);

    const expected = cold('--c', { c: outcome });
    expect(effects.loadProjects$).toBeObservable(expected);
  });
});
```

---

## Summary

This code implementation guide provides production-ready patterns for:
- Standalone component architecture
- Advanced routing with guards and resolvers
- Type-safe reactive forms
- Sophisticated DI patterns
- Performance optimization techniques
- RxJS concurrency and error handling
- Complete NgRx state management
- Resilient integration patterns

Each pattern is battle-tested and represents industry best practices for enterprise Angular applications.
