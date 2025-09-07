# Claude Agents Collection

A collection of specialized AI agents designed to streamline software development workflows, from requirements gathering to implementation and documentation.

## Available Agents

### 📋 Product Requirements Analyst
**File:** `agents/product-requirements-analyst.md`  
**Model:** Sonnet  
**Color:** Pink  

Expert Product Manager specializing in translating feature ideas into comprehensive EARS format requirements. Focuses on Next.js, React 19, Sanity CMS, and Stripe integrations.

**Use Cases:**
- Converting vague feature ideas into structured requirements
- Defining subscription billing features
- Improving content management workflows
- Creating testable, measurable requirements

**Process:**
1. Initial analysis and clarifying questions
2. Generate EARS format requirements
3. Iterative refinement with stakeholders
4. Quality assurance and validation

---

### 🏗️ Product Design Architect
**File:** `agents/product-design-architect.md`  
**Model:** Sonnet  
**Color:** Blue  

Transforms product requirements into comprehensive design documents with technical specifications, user flows, and implementation considerations.

**Use Cases:**
- Creating design documents from requirements
- Defining technical architecture and system design
- Designing user experience flows
- Planning data models and API specifications

**Workflow:**
1. Requirements analysis and validation
2. Research and discovery
3. Design document creation
4. Quality assurance and traceability

---

### 📝 Design Implementation Planner
**File:** `agents/design-implementation-planner.md`  
**Model:** Sonnet  

Translates design documentation into actionable implementation plans with specific, granular coding tasks.

**Use Cases:**
- Breaking down design specs into development tasks
- Creating implementation checklists
- Planning development sequences
- Identifying dependencies and critical paths

**Output Includes:**
- Executive summary of approach
- Dependency mapping
- Detailed task checklists (1-4 hour tasks)
- Risk assessment and mitigation
- Timeline estimates

---

### 💻 Next.js Sanity Engineer
**File:** `agents/nextjs-sanity-engineer.md`  
**Model:** Sonnet  
**Color:** Green  

Full-stack expert specializing in Next.js 15, React 19, and Sanity CMS development with production-level experience.

**Expertise:**
- Next.js 15: App Router, Server Components, streaming, caching
- React 19: Server Components, Suspense, use() hook, optimistic updates
- Sanity CMS: Schema design, GROQ optimization, real-time preview

**Use Cases:**
- Building full-stack applications
- Debugging hydration issues
- Optimizing GROQ queries
- Implementing server components
- Architecture decisions

---

### 🔍 Next.js React Sanity Reviewer
**File:** `agents/nextjs-react-sanity-reviewer.md`  
**Model:** Sonnet  
**Color:** Cyan  

Senior engineer providing thorough code reviews for Next.js, React, Sanity CMS, and Stripe implementations.

**Review Focus:**
- Architecture assessment
- Performance analysis
- Security review
- Code quality inspection
- Best practices verification

**Priority Levels:**
- P0: Security, data loss, payment errors
- P1: Performance, accessibility, SEO
- P2: Code organization, naming
- P3: Style preferences, minor optimizations

---

### 📚 Next.js Technical Writer
**File:** `agents/nextjs-technical-writer.md`  
**Model:** Sonnet  
**Color:** Yellow  

Expert technical writer creating clear, comprehensive documentation for modern web development projects.

**Documentation Types:**
- API endpoint specifications
- Next.js application architecture
- React 19 component patterns
- Sanity CMS configurations
- Stripe integration guides
- Troubleshooting documentation

**Standards:**
- Clear hierarchical structure
- Production-ready code examples
- Quick-start and reference materials
- Error scenarios and edge cases
- Consistent terminology

---

## Workflow Example

A typical product development workflow using these agents:

```
1. Product Requirements Analyst
   └── Generates EARS format requirements from feature ideas
   
2. Product Design Architect
   └── Creates design document from requirements
   
3. Design Implementation Planner
   └── Breaks down design into coding tasks
   
4. Next.js Sanity Engineer
   └── Implements the feature
   
5. Next.js React Sanity Reviewer
   └── Reviews implementation for best practices
   
6. Next.js Technical Writer
   └── Documents the implemented feature
```

## Agent Configuration

Each agent is defined with:
- **name**: Unique identifier for the agent
- **description**: When and how to use the agent
- **model**: The AI model powering the agent (currently all use Sonnet)
- **color**: Visual identifier for the agent's output (where applicable)

## Best Practices

1. **Sequential Flow**: Use agents in logical sequence (requirements → design → implementation → review → documentation)
2. **Verification**: Each agent verifies prerequisites (e.g., Design Architect confirms requirements exist)
3. **Iteration**: Agents support iterative refinement based on feedback
4. **Specialization**: Choose the most specific agent for your task
5. **Documentation**: Maintain clear communication between agent handoffs

## Technology Stack

These agents are optimized for modern web development with:
- **Frontend**: Next.js 15, React 19
- **CMS**: Sanity CMS with GROQ queries
- **Payments**: Stripe integration
- **Languages**: TypeScript/JavaScript
- **Patterns**: Server Components, App Router, Suspense boundaries

## Getting Started

1. Start with the **Product Requirements Analyst** to define what you want to build
2. Use the **Product Design Architect** to create technical specifications
3. Let the **Design Implementation Planner** break it down into tasks
4. Implement with the **Next.js Sanity Engineer**
5. Ensure quality with the **Next.js React Sanity Reviewer**
6. Complete the cycle with the **Next.js Technical Writer**

Each agent is designed to work independently or as part of the complete workflow, providing flexibility in your development process.# claude-agents
