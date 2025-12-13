# Specification Creation System - Detailed Implementation Plan

## Overview

This plan implements a template-based specification generation system with three core modules: **Templates**, **Requirements**, and **Specification Generation**. Templates are work-item modules with PlateJS editors and type definitions. Users select templates, filter compatible requirements by type, and generate merged specifications.

---

## System Architecture

```mermaid
flowchart TD
    Templates[Templates Module]
    Requirements[Requirements Module]
    SpecGen[Specification Generator]
    API[Backend API]
    
    Templates -->|Define Types| SpecGen
    Requirements -->|Filtered by Type| SpecGen
    SpecGen -->|Merge Content| Specification[Generated Specification]
    API -->|/types endpoint| Templates
    API -->|POST specification| Specification
    
    style Templates fill:#e1f5ff
    style Requirements fill:#fff4e1
    style SpecGen fill:#e8f5e8
    style Specification fill:#f0e8ff
```

---

## Feature 1: Templates Module (Work Item)

### Implementation

Templates function as a new work-item module similar to Categories, Severities, and Tags, using the existing `WorkItemModulePage` infrastructure.

**File**: [`src/app/[locale]/board/work-items/templates/page.tsx`](src/app/[locale]/board/work-items/templates/page.tsx)

### Data Structure

```typescript
interface Template extends BaseWorkItemEntity {
  id: string;
  name: string;
  description: string;
  content: Value; // PlateJS/Slate format
  types: string[]; // ["User Story", "Test Case", "Epic", "Feature"]
  scope: string;
  active: boolean;
  created_by: string;
  created_at: string;
  updated_by: string;
  updated_at: string;
}
```

### Configuration

**File**: [`src/app/[locale]/board/work-items/templates/config.ts`](src/app/[locale]/board/work-items/templates/config.ts)

Leverage `createBaseWorkItemConfig` from [`src/hooks/work-item-modules/configUtils.ts`](src/hooks/work-item-modules/configUtils.ts):

```typescript
export const templateConfig = createBaseWorkItemConfig({
  entityName: "template",
  entityDisplayName: "Template",
  tableId: "templates-table",
  dataHook: useTemplatesData,
  apiActions: templateApiActions,
  columnCreator: createTemplateColumns,
  filterGroups: templateFilterGroups,
  scopeOptions: TEMPLATE_SCOPE_OPTIONS,
});
```

### Custom Actions

Add a "View/Edit Template" action button that opens the PlateJS editor:

```typescript
customActions: (row) => (
  <CustomButton onClick={() => router.push(`/board/work-items/templates/editor?id=${row.original.id}`)}>
    <Edit2 className="h-4 w-4" />
  </CustomButton>
)
```

---

## Feature 2: Template Editor with Type Selector

### User Flow

```mermaid
sequenceDiagram
    participant User
    participant Editor as Template Editor
    participant TypeDropdown as Type Selector
    participant API as /types Endpoint
    participant PlateJS as Plate Editor
    
    User->>Editor: Click "Create Template"
    Editor->>TypeDropdown: Render type dropdown
    User->>TypeDropdown: Select types (multi-select)
    TypeDropdown->>API: GET /types?types=["User Story"]
    API-->>TypeDropdown: Return template content
    TypeDropdown->>PlateJS: Auto-populate editor
    User->>PlateJS: Edit content
    User->>Editor: Save template
    Editor->>API: POST /templates
```

### Implementation

**File**: [`src/app/[locale]/board/work-items/templates/editor/page.tsx`](src/app/[locale]/board/work-items/templates/editor/page.tsx)

**Base on**: Existing AI editor structure at [`src/app/[locale]/board/work-items/ai/editor/page.tsx`](src/app/[locale]/board/work-items/ai/editor/page.tsx)

### Type Selector Component

Add multi-select dropdown in the toolbar:

```typescript
<MultiSelect
  value={selectedTypes}
  onValueChange={handleTypesChange}
  options={ARTIFACT_TYPE_OPTIONS}
  placeholder="Select compatible types"
/>
```

When types are selected:

1. Call API: `GET /api/templates/types?types=["User Story","Test Case"]`
2. Receive PlateJS-formatted content
3. Auto-populate editor with returned content

### Toolbar Integration

Add the type selector to `FixedToolbarKit` component in the template editor, positioned after the title field.

---

## Feature 3: Specification Generation Flow

### User Journey

```mermaid
flowchart LR
    A[User clicks Create Specification] --> B[Select Template Dialog]
    B --> C{Has Template?}
    C -->|Yes| D[Show Type-Filtered Requirements]
    C -->|No| E[Create Blank Spec]
    D --> F[User selects requirements multi-select]
    F --> G[Preview merged content optional]
    G --> H[Generate Specification]
    H --> I[Open in Editor]
    
    style A fill:#e1f5ff
    style D fill:#fff4e1
    style H fill:#e8f5e8
    style I fill:#f0e8ff
```

### Create Specification Dialog

**File**: [`src/app/[locale]/board/documents/_components/CreateSpecificationDialog.tsx`](src/app/[locale]/board/documents/_components/CreateSpecificationDialog.tsx)

**Enhance existing**: [`src/app/[locale]/board/documents/_components/CreateSpecification.tsx`](src/app/[locale]/board/documents/_components/CreateSpecification.tsx)

### Multi-Step Dialog Structure

#### Step 1: Template Selection

```typescript
<Select value={selectedTemplate} onValueChange={setSelectedTemplate}>
  <SelectTrigger>
    <SelectValue placeholder="Choose template (optional)" />
  </SelectTrigger>
  <SelectContent>
    {templates.map(t => <SelectItem value={t.id}>{t.name}</SelectItem>)}
  </SelectContent>
</Select>
```

#### Step 2: Requirements Selection (Conditionally Rendered)

Only show if template is selected. Filter requirements by template types:

```typescript
const compatibleRequirements = requirements.filter(req => 
  selectedTemplate.types.includes(req.type)
);

<Command>
  <CommandInput placeholder="Search requirements..." />
  <CommandList>
    {compatibleRequirements.map(req => (
      <CommandItem>
        <Checkbox 
          checked={selectedRequirements.includes(req.id)}
          onCheckedChange={() => toggleRequirement(req.id)}
        />
        <span>{req.title} - {req.type}</span>
      </CommandItem>
    ))}
  </CommandList>
</Command>
```

#### Step 3: Specification Details

```typescript
<InputCustom label="Specification Name" value={name} onChange={setName} />
<TextareaCustom label="Description" value={description} onChange={setDescription} />
```

---

## Feature 4: Content Merging Logic

### Merge Strategy

```mermaid
flowchart TD
    A[Start Merge] --> B[Get Template Content]
    B --> C[Get Selected Requirements]
    C --> D[For each requirement]
    D --> E[Append requirement content as new blocks]
    E --> F{More requirements?}
    F -->|Yes| D
    F -->|No| G[Return merged Value array]
    G --> H[Set as editor initial value]
    
    style B fill:#e1f5ff
    style E fill:#fff4e1
    style G fill:#e8f5e8
```

### Implementation

**File**: [`src/lib/utils/content-merger.ts`](src/lib/utils/content-merger.ts)

```typescript
export function mergeTemplateWithRequirements(
  templateContent: Value,
  requirements: Requirement[]
): Value {
  const mergedContent: Value = [...templateContent];
  
  requirements.forEach(req => {
    // Add separator
    mergedContent.push({
      type: 'h2',
      children: [{ text: req.title }]
    });
    
    // Append requirement content
    mergedContent.push(...req.content);
  });
  
  return mergedContent;
}
```

---

## Feature 5: Backend API Integration

### New API Endpoints

#### 1. GET /api/templates/types

**Purpose**: Return template content for selected types

**Request**:

```json
{
  "types": ["User Story", "Test Case"]
}
```

**Response**:

```json
{
  "status": true,
  "data": {
    "content": [...] // PlateJS Value format
  }
}
```

#### 2. GET /api/templates

**Purpose**: List all templates

**Response**:

```json
{
  "status": true,
  "data": [
    {
      "id": "1",
      "name": "User Story Template",
      "types": ["User Story"],
      "content": [...],
      "active": true
    }
  ]
}
```

#### 3. POST /api/specifications/generate

**Purpose**: Create specification from template + requirements

**Request**:

```json
{
  "name": "Authentication Specification",
  "template_id": "1",
  "requirement_ids": ["req-1", "req-2"],
  "merged_content": [...]
}
```

**Response**:

```json
{
  "status": true,
  "data": {
    "specification_id": "spec-123",
    "redirect_url": "/board/specifications/edit?id=spec-123"
  }
}
```

### API Action Files

**Create**:

- [`src/lib/actions/template-actions.ts`](src/lib/actions/template-actions.ts) - CRUD operations for templates
- [`src/lib/actions/specification-generation-actions.ts`](src/lib/actions/specification-generation-actions.ts) - Specification generation logic

---

## Feature 6: Requirements Filtering

### Type Compatibility Filter

**File**: [`src/hooks/useRequirementFiltering.ts`](src/hooks/useRequirementFiltering.ts)

```typescript
export function useRequirementFiltering(
  requirements: Requirement[],
  templateTypes: string[]
) {
  return useMemo(() => {
    if (!templateTypes.length) return requirements;
    
    return requirements.filter(req => 
      templateTypes.includes(req.type)
    );
  }, [requirements, templateTypes]);
}
```

---

## Detailed User Flows

### Flow 1: Create Template

```mermaid
stateDiagram-v2
    [*] --> TemplatesPage
    TemplatesPage --> ClickCreate: User clicks "Create Template"
    ClickCreate --> EditorPage: Navigate to editor
    EditorPage --> EnterDetails: Enter name, description
    EnterDetails --> SelectTypes: Select compatible types
    SelectTypes --> FetchContent: API fetches type content
    FetchContent --> EditContent: Auto-populate & edit
    EditContent --> Save: Click save
    Save --> TemplatesPage: Return to list
    TemplatesPage --> [*]
```

### Flow 2: Generate Specification

```mermaid
stateDiagram-v2
    [*] --> SpecsPage
    SpecsPage --> OpenDialog: Click "Create Specification"
    OpenDialog --> SelectTemplate: Choose template (optional)
    SelectTemplate --> FilterRequirements: Requirements filtered by type
    FilterRequirements --> SelectRequirements: Multi-select requirements
    SelectRequirements --> EnterSpecDetails: Enter spec name/description
    EnterSpecDetails --> Submit: Click "Generate"
    Submit --> MergeContent: Backend merges content
    MergeContent --> SpecEditor: Open in editor
    SpecEditor --> [*]
```

---

## Technical Implementation Details

### 1. Work Item Module Configuration

Use existing pattern from [`src/app/[locale]/board/work-items/categories/config.ts`](src/app/[locale]/board/work-items/categories/config.ts):

```typescript
export const templateConfig: WorkItemModuleConfig<Template> = {
  entityName: "template",
  entityNamePlural: "templates",
  entityDisplayName: "Template",
  entityDisplayNamePlural: "Templates",
  tableId: "templates-table",
  searchPlaceholder: "Search templates...",
  dataHook: useTemplatesData,
  apiActions: templateApiActions,
  columnCreator: createTemplateColumns,
  filterGroups: templateFilterGroups,
  scopeOptions: TEMPLATE_SCOPE_OPTIONS,
  CreateComponent: CreateTemplateDialog,
  EditDialogComponent: EditTemplateDialog,
  defaultColumnSizing: { name: 300, types: 200 },
  customHandlers: { onViewTemplate: handleViewTemplate },
  customActions: (row) => <ViewEditButton />,
  hideDefaultEditButton: true,
  apiFieldMappings: {
    idField: "templateId",
    idsField: "templateIds"
  },
  pageHeader: {
    title: "Templates",
    description: "Manage specification templates with PlateJS content"
  }
};
```

### 2. PlateJS Editor Integration

Reuse existing editor infrastructure from [`src/components/shared/EditPageContent.tsx`](src/components/shared/EditPageContent.tsx):

- Import `EditorKit`, `FixedToolbarKit`, `FloatingToolbarKit`
- Use `createPlateEditor` with template content as initial value
- Add custom type selector in toolbar

### 3. Multi-Select Requirements UI

Use existing Command components from [`src/app/[locale]/board/documents/edit/sortable-item.tsx`](src/app/[locale]/board/documents/edit/sortable-item.tsx):

```typescript
<Command>
  <CommandInput placeholder="Search requirements..." />
  <CommandList>
    <CommandEmpty>No requirements found.</CommandEmpty>
    <CommandGroup>
      {compatibleRequirements.map(req => (
        <CommandItem key={req.id}>
          <Checkbox 
            checked={selectedRequirements.includes(req.id)}
            onCheckedChange={() => toggleRequirement(req.id)}
          />
          <div className="ml-2">
            <div className="font-medium">{req.title}</div>
            <div className="text-sm text-muted-foreground">{req.type}</div>
          </div>
        </CommandItem>
      ))}
    </CommandGroup>
  </CommandList>
</Command>
```

### 4. Type Management

Define artifact types consistently across the application. Reference existing types from [`src/app/[locale]/board/documents/edit/sortable-item.tsx`](src/app/[locale]/board/documents/edit/sortable-item.tsx):

```typescript
export const ARTIFACT_TYPE_OPTIONS = [
  { value: "Epic", label: "Epic" },
  { value: "Feature", label: "Feature" },
  { value: "User Story", label: "User Story" },
  { value: "Task", label: "Task" },
  { value: "Bug", label: "Bug" },
  { value: "Requirement", label: "Requirement" },
  { value: "Spec", label: "Spec" },
  { value: "Test", label: "Test" },
];
```

---

## Files to Create/Modify

### New Files

1. [`src/app/[locale]/board/work-items/templates/page.tsx`](src/app/[locale]/board/work-items/templates/page.tsx) - Templates list page
2. [`src/app/[locale]/board/work-items/templates/config.ts`](src/app/[locale]/board/work-items/templates/config.ts) - Module configuration
3. [`src/app/[locale]/board/work-items/templates/editor/page.tsx`](src/app/[locale]/board/work-items/templates/editor/page.tsx) - PlateJS editor
4. [`src/app/[locale]/board/work-items/templates/_components/columns.ts`](src/app/[locale]/board/work-items/templates/_components/columns.ts) - Table columns
5. [`src/app/[locale]/board/work-items/templates/_components/CreateTemplateDialog.tsx`](src/app/[locale]/board/work-items/templates/_components/CreateTemplateDialog.tsx) - Create dialog
6. [`src/lib/actions/template-actions.ts`](src/lib/actions/template-actions.ts) - API actions
7. [`src/lib/utils/content-merger.ts`](src/lib/utils/content-merger.ts) - Content merging logic
8. [`src/hooks/useTemplatesData.ts`](src/hooks/useTemplatesData.ts) - Data fetching hook
9. [`src/hooks/useRequirementFiltering.ts`](src/hooks/useRequirementFiltering.ts) - Filtering hook
10. [`src/types/template.ts`](src/types/template.ts) - TypeScript types

### Modified Files

1. [`src/app/[locale]/board/documents/_components/CreateSpecification.tsx`](src/app/[locale]/board/documents/_components/CreateSpecification.tsx) - Add template selection + requirements multi-select
2. [`src/config/sidebarConfig.ts`](src/config/sidebarConfig.ts) - Add Templates menu item
3. [`messages/en.json`](messages/en.json) - Add translations
4. [`messages/fr.json`](messages/fr.json) - Add French translations

---

## Implementation Phases

### Phase 1: Templates Module (Days 1-2)

- Create templates work-item module
- Implement CRUD operations
- Add to sidebar navigation

### Phase 2: Template Editor (Days 3-4)

- Create PlateJS editor page
- Add type selector dropdown
- Implement auto-populate from /types API

### Phase 3: Requirements Filtering (Day 5)

- Implement type-based filtering hook
- Update requirements data structure if needed

### Phase 4: Specification Generation (Days 6-7)

- Enhance CreateSpecification dialog
- Add multi-select requirements UI
- Implement content merging logic

### Phase 5: Backend Integration (Days 8-9)

- Create API endpoints
- Wire up frontend to backend
- Test end-to-end flow

### Phase 6: Polish & Testing (Day 10)

- Add loading states
- Error handling
- User feedback (toasts)
- Integration testing

---

## Success Criteria

✅ Users can create templates with PlateJS content and defined types

✅ Type selector auto-populates editor with backend content

✅ Specification creation dialog filters requirements by template type

✅ Users can multi-select requirements via checkboxes

✅ Content merges correctly (template + requirements appended)

✅ Generated specifications open in editor with merged content

✅ All CRUD operations work for templates module

✅ Proper error handling and user feedback throughout

---

## Technical Notes

- Leverage existing `WorkItemModulePage` for consistent UX
- Reuse PlateJS editor infrastructure from ideas/features
- Follow existing patterns from categories/severities modules
- Use `useAdvancedFilter` for template filtering
- Maintain dark mode compatibility with semantic classes
- Follow TypeScript strict mode guidelines
