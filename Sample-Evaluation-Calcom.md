```json
{
  "meta": {
    "projectName": "cal.com",
    "repoUrl": "https://github.com/calcom/cal.com",
    "evaluatedAt": "2025-02-01",
    "evaluator": "example",
    "techStack": ["Next.js", "TypeScript", "Prisma", "tRPC", "Tailwind", "Turborepo"],
    "projectType": "monorepo"
  },
  "dimensions": {
    "infrastructure": {
      "projectStructure": {
        "score": 5,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "Excellent monorepo structure with Turborepo. Clear separation: apps/, packages/, tooling/",
        "keyFiles": [
          "turbo.json",
          "apps/web/",
          "packages/lib/",
          "packages/ui/",
          "packages/trpc/"
        ],
        "patterns": [
          "Feature-based package splitting",
          "Shared UI library as separate package",
          "API layer (tRPC) as dedicated package"
        ]
      },
      "dependencyManagement": {
        "score": 4,
        "weight": 0.6,
        "extractPriority": "medium",
        "notes": "Uses yarn workspaces with good hoisting config",
        "keyFiles": ["package.json", ".yarnrc.yml"],
        "patterns": ["Workspace protocol for internal deps"]
      },
      "buildSystem": {
        "score": 5,
        "weight": 0.6,
        "extractPriority": "high",
        "notes": "Turborepo with excellent caching and parallel builds",
        "keyFiles": ["turbo.json"],
        "patterns": [
          "Task pipeline definitions",
          "Remote caching setup",
          "Selective builds based on changes"
        ]
      },
      "environmentConfig": {
        "score": 4,
        "weight": 0.7,
        "extractPriority": "medium",
        "notes": "Zod-validated env vars with clear documentation",
        "keyFiles": ["apps/web/env.mjs", ".env.example"],
        "patterns": ["Runtime env validation with Zod", "Comprehensive .env.example"]
      }
    },
    "conventions": {
      "codeStyle": {
        "score": 4,
        "weight": 0.7,
        "extractPriority": "medium",
        "notes": "ESLint + Prettier, consistent naming",
        "keyFiles": [".eslintrc.js", ".prettierrc"],
        "patterns": ["Shared eslint config package"]
      },
      "typeSystem": {
        "score": 5,
        "weight": 0.9,
        "extractPriority": "high",
        "notes": "Excellent TypeScript usage with strict mode, Zod for runtime validation",
        "keyFiles": [
          "tsconfig.json",
          "packages/prisma/zod/",
          "packages/trpc/server/routers/"
        ],
        "patterns": [
          "Zod schemas generated from Prisma",
          "End-to-end type safety with tRPC",
          "Shared types package"
        ]
      },
      "errorHandling": {
        "score": 4,
        "weight": 1.0,
        "extractPriority": "high",
        "notes": "tRPC error handling with custom error codes",
        "keyFiles": ["packages/trpc/server/trpc.ts"],
        "patterns": [
          "TRPCError with custom codes",
          "Error boundaries in React",
          "Sentry integration for error tracking"
        ]
      },
      "logging": {
        "score": 3,
        "weight": 0.7,
        "extractPriority": "low",
        "notes": "Basic logging, could be more structured",
        "keyFiles": [],
        "patterns": []
      }
    },
    "architecture": {
      "moduleBoundaries": {
        "score": 5,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "Clean package boundaries, clear public APIs via index.ts",
        "keyFiles": ["packages/"],
        "patterns": [
          "Each package has single responsibility",
          "Barrel exports for public API",
          "Internal modules hidden from external access"
        ]
      },
      "apiDesign": {
        "score": 5,
        "weight": 0.9,
        "extractPriority": "high",
        "notes": "tRPC provides excellent type-safe API layer",
        "keyFiles": [
          "packages/trpc/server/routers/",
          "packages/trpc/server/middlewares/"
        ],
        "patterns": [
          "Router-based organization",
          "Middleware for auth, rate limiting",
          "Input validation with Zod",
          "Procedure-level permissions"
        ]
      },
      "dataModeling": {
        "score": 5,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "Prisma schema is well-organized with clear relationships",
        "keyFiles": ["packages/prisma/schema.prisma"],
        "patterns": [
          "Soft delete pattern",
          "Audit fields (createdAt, updatedAt)",
          "Relation naming conventions",
          "Schema comments for documentation"
        ]
      },
      "stateManagement": {
        "score": 4,
        "weight": 0.7,
        "extractPriority": "medium",
        "notes": "React Query for server state, zustand for local",
        "keyFiles": [],
        "patterns": ["Server state via tRPC/React Query", "Form state with react-hook-form"]
      }
    },
    "reliability": {
      "testingStrategy": {
        "score": 4,
        "weight": 1.0,
        "extractPriority": "high",
        "notes": "Good E2E coverage with Playwright, unit tests with Vitest",
        "keyFiles": [
          "apps/web/playwright/",
          "packages/lib/__tests__/"
        ],
        "patterns": [
          "Playwright for E2E",
          "Vitest for unit tests",
          "Test fixtures for Prisma data"
        ]
      },
      "inputValidation": {
        "score": 5,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "Zod validation at API boundary",
        "keyFiles": ["packages/trpc/server/routers/"],
        "patterns": [
          "All tRPC inputs validated with Zod",
          "Shared validation schemas",
          "Custom Zod refinements for business rules"
        ]
      },
      "faultTolerance": {
        "score": 3,
        "weight": 0.7,
        "extractPriority": "low",
        "notes": "Basic error handling, limited retry logic",
        "keyFiles": [],
        "patterns": []
      }
    },
    "operations": {
      "cicd": {
        "score": 4,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "GitHub Actions with good parallelization",
        "keyFiles": [".github/workflows/"],
        "patterns": [
          "Turborepo cache in CI",
          "Parallel lint/type/test jobs",
          "Preview deployments on PR"
        ]
      },
      "deployment": {
        "score": 4,
        "weight": 0.6,
        "extractPriority": "medium",
        "notes": "Vercel deployment with good env management",
        "keyFiles": ["vercel.json"],
        "patterns": ["Preview deployments", "Environment-specific configs"]
      },
      "security": {
        "score": 4,
        "weight": 0.9,
        "extractPriority": "medium",
        "notes": "Good auth setup with NextAuth, RBAC implementation",
        "keyFiles": ["packages/features/auth/"],
        "patterns": [
          "NextAuth.js integration",
          "Role-based permissions",
          "API rate limiting"
        ]
      }
    },
    "devExperience": {
      "documentation": {
        "score": 4,
        "weight": 0.7,
        "extractPriority": "medium",
        "notes": "Good README, developer docs site",
        "keyFiles": ["README.md", "CONTRIBUTING.md"],
        "patterns": ["Comprehensive README", "Self-hosting guide"]
      },
      "localDev": {
        "score": 4,
        "weight": 0.6,
        "extractPriority": "medium",
        "notes": "Docker compose for deps, good dx scripts",
        "keyFiles": ["docker-compose.yaml", "package.json scripts"],
        "patterns": ["One-command setup", "Docker for Postgres/Redis"]
      },
      "contributing": {
        "score": 4,
        "weight": 0.5,
        "extractPriority": "low",
        "notes": "Clear contribution guidelines",
        "keyFiles": ["CONTRIBUTING.md", ".github/PULL_REQUEST_TEMPLATE.md"],
        "patterns": ["PR template", "Issue templates"]
      }
    },
    "integration": {
      "externalServices": {
        "score": 4,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "Clean integration patterns for calendar APIs",
        "keyFiles": ["packages/app-store/"],
        "patterns": [
          "App store architecture for integrations",
          "Credential management",
          "OAuth flow abstraction"
        ]
      },
      "databaseAccess": {
        "score": 5,
        "weight": 0.8,
        "extractPriority": "high",
        "notes": "Prisma with excellent practices",
        "keyFiles": ["packages/prisma/"],
        "patterns": [
          "Prisma client extension",
          "Seeding scripts",
          "Migration workflow"
        ]
      },
      "messageQueue": {
        "score": 3,
        "weight": 0.5,
        "extractPriority": "skip",
        "notes": "Limited queue usage",
        "keyFiles": [],
        "patterns": []
      }
    }
  },
  "extractedPrompts": [
    {
      "dimension": "infrastructure.projectStructure",
      "name": "turborepo-monorepo-structure",
      "description": "Turborepo monorepo structure for full-stack Next.js apps",
      "sourceFiles": ["turbo.json", "packages/", "apps/"],
      "prompt": "# Monorepo Structure (Turborepo)\n\n## Directory Layout\n```\nroot/\n├── apps/\n│   ├── web/          # Main Next.js app\n│   └── docs/         # Documentation site\n├── packages/\n│   ├── ui/           # Shared React components\n│   ├── lib/          # Shared utilities\n│   ├── trpc/         # API layer\n│   ├── prisma/       # Database schema & client\n│   ├── config/       # Shared configs (eslint, tsconfig)\n│   └── types/        # Shared TypeScript types\n└── tooling/\n    └── scripts/      # Build & dev scripts\n```\n\n## Key Principles\n- Each package has single responsibility\n- Packages expose public API via index.ts barrel export\n- Internal modules use src/ directory\n- Shared configs in dedicated config package\n- Use workspace protocol for internal deps: \"@acme/ui\": \"workspace:*\"",
      "tags": ["monorepo", "turborepo", "nextjs", "structure"]
    },
    {
      "dimension": "conventions.typeSystem",
      "name": "trpc-zod-type-safety",
      "description": "End-to-end type safety with tRPC and Zod",
      "sourceFiles": ["packages/trpc/", "packages/prisma/zod/"],
      "prompt": "# Type System (tRPC + Zod)\n\n## Principles\n- All API inputs validated with Zod schemas\n- Types inferred from Zod schemas (z.infer<typeof schema>)\n- Prisma types extended with Zod for runtime validation\n- No manual type duplication\n\n## Pattern\n```typescript\n// Define Zod schema\nconst createUserInput = z.object({\n  email: z.string().email(),\n  name: z.string().min(1).max(100),\n});\n\n// Type is inferred\ntype CreateUserInput = z.infer<typeof createUserInput>;\n\n// Use in tRPC router\nexport const userRouter = router({\n  create: protectedProcedure\n    .input(createUserInput)\n    .mutation(async ({ input, ctx }) => {\n      // input is fully typed\n      return ctx.prisma.user.create({ data: input });\n    }),\n});\n```\n\n## File Organization\n- packages/trpc/server/routers/{domain}.ts - Router definitions\n- packages/prisma/zod/ - Generated Zod schemas from Prisma\n- packages/types/ - Shared type definitions",
      "tags": ["typescript", "trpc", "zod", "type-safety"]
    },
    {
      "dimension": "architecture.apiDesign",
      "name": "trpc-router-organization",
      "description": "tRPC router organization pattern",
      "sourceFiles": ["packages/trpc/server/routers/"],
      "prompt": "# API Design (tRPC Routers)\n\n## Router Organization\n```\npackages/trpc/server/\n├── routers/\n│   ├── _app.ts        # Root router that merges all\n│   ├── user.ts        # User-related procedures\n│   ├── booking.ts     # Booking-related procedures\n│   └── admin/         # Admin-only routers\n├── middlewares/\n│   ├── auth.ts        # Authentication middleware\n│   └── rateLimit.ts   # Rate limiting\n└── trpc.ts            # tRPC initialization & base procedures\n```\n\n## Procedure Types\n- `publicProcedure` - No auth required\n- `protectedProcedure` - Requires authenticated user\n- `adminProcedure` - Requires admin role\n\n## Middleware Pattern\n```typescript\nconst isAuthed = t.middleware(({ ctx, next }) => {\n  if (!ctx.session?.user) {\n    throw new TRPCError({ code: 'UNAUTHORIZED' });\n  }\n  return next({\n    ctx: { ...ctx, user: ctx.session.user },\n  });\n});\n\nexport const protectedProcedure = t.procedure.use(isAuthed);\n```",
      "tags": ["api", "trpc", "router", "middleware"]
    },
    {
      "dimension": "reliability.testingStrategy",
      "name": "playwright-e2e-pattern",
      "description": "E2E testing pattern with Playwright",
      "sourceFiles": ["apps/web/playwright/"],
      "prompt": "# E2E Testing (Playwright)\n\n## Directory Structure\n```\napps/web/playwright/\n├── fixtures/\n│   ├── users.ts      # Test user factories\n│   └── base.ts       # Extended test with fixtures\n├── tests/\n│   ├── auth.spec.ts\n│   └── booking.spec.ts\n└── playwright.config.ts\n```\n\n## Key Patterns\n1. **Custom fixtures** - Extend base test with authenticated users\n```typescript\nexport const test = base.extend<{ user: User }>({ \n  user: async ({ page }, use) => {\n    const user = await createTestUser();\n    await loginAs(page, user);\n    await use(user);\n    await deleteTestUser(user.id);\n  },\n});\n```\n\n2. **Page objects** - Encapsulate page interactions\n3. **Database seeding** - Use Prisma to set up test data\n4. **Isolated tests** - Each test gets fresh data\n\n## Commands\n- `pnpm test:e2e` - Run all E2E tests\n- `pnpm test:e2e:ui` - Run with Playwright UI",
      "tags": ["testing", "e2e", "playwright"]
    },
    {
      "dimension": "integration.externalServices",
      "name": "app-store-integration-pattern",
      "description": "Plugin/App store architecture for external integrations",
      "sourceFiles": ["packages/app-store/"],
      "prompt": "# External Service Integration (App Store Pattern)\n\n## Architecture\nEach integration is a self-contained \"app\" with standardized interface:\n\n```\npackages/app-store/\n├── _appRegistry.ts    # Registry of all apps\n├── _utils/            # Shared utilities\n├── googlecalendar/\n│   ├── index.ts       # App definition\n│   ├── api.ts         # API handlers\n│   ├── lib.ts         # Business logic\n│   └── zod.ts         # Input/output schemas\n└── zoom/\n    └── ...\n```\n\n## App Interface\n```typescript\ninterface App {\n  name: string;\n  slug: string;\n  category: 'calendar' | 'video' | 'payment';\n  \n  // OAuth configuration\n  oauth?: {\n    authUrl: string;\n    tokenUrl: string;\n    scopes: string[];\n  };\n  \n  // Handlers\n  handlers: {\n    setup: (credentials: Credentials) => Promise<void>;\n    sync: (ctx: Context) => Promise<void>;\n  };\n}\n```\n\n## Benefits\n- Consistent integration interface\n- Easy to add new integrations\n- Credential management centralized\n- Per-integration error handling",
      "tags": ["integration", "plugin", "oauth", "architecture"]
    }
  ],
  "summary": {
    "overallScore": 4.3,
    "topStrengths": [
      "Excellent monorepo structure with Turborepo",
      "End-to-end type safety with tRPC + Zod + Prisma",
      "Clean package boundaries and module organization",
      "App store pattern for external integrations"
    ],
    "notablePatterns": [
      "Zod schemas generated from Prisma for validation",
      "tRPC middleware for auth and rate limiting",
      "Playwright fixtures for E2E testing",
      "Self-contained app store architecture"
    ],
    "recommendations": "This project is excellent for extracting patterns related to: monorepo structure, type-safe APIs with tRPC, Prisma best practices, and integration architecture. The logging and fault tolerance dimensions are weaker and not recommended for extraction."
  }
}
```