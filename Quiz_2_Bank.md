# Final exam practice · Quiz 2

200 distinct questions across eight topics. Each question has one best answer. Load this file using “Use the original Markdown bank” in the first quiz website, or study from the answer and explanation below each question.

## Documentation

[Bun](https://bun.com/docs/) · [Tailwind CSS](https://tailwindcss.com/docs/responsive-design) · [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) · [React](https://react.dev/reference/react) · [Next.js App Router](https://nextjs.org/docs/app) · [TanStack Query v5](https://tanstack.com/query/v5/docs/framework/react/overview) · [shadcn/ui](https://ui.shadcn.com/docs/components) · [WAI dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) · [Git](https://git-scm.com/docs) · [GitHub](https://docs.github.com/en) · [Husky](https://typicode.github.io/husky/)

## Bun

### 1. Choose one answer.

Which engine executes JavaScript in Bun?

- A. JavaScriptCore
- B. V8
- C. Hermes
- D. SpiderMonkey

**Answer:** A. JavaScriptCore

**Why:** Bun uses the JavaScriptCore engine from the WebKit project.

### 2. Choose one answer.

Which Bun feature resolves and installs the packages listed in a manifest?

- A. HTTP server
- B. Bundler
- C. Package manager
- D. Test runner

**Answer:** C. Package manager

**Why:** Dependency installation is the package manager’s job.

### 3. Choose one answer.

You are starting a Bun project in an empty directory. Which command initializes it?

- A. bun test
- B. bun install --frozen-lockfile
- C. bun build app.ts
- D. bun init

**Answer:** D. bun init

**Why:** Initialization creates starter project files.

### 4. Choose one answer.

In a project with app.ts and no script named app.ts, which command executes the file?

- A. bun run app.ts
- B. bun remove app.ts
- C. bun add app.ts
- D. bun build app.ts

**Answer:** A. bun run app.ts

**Why:** The run command executes the entry file.

### 5. Choose one answer.

The package.json scripts object defines "check": "tsc --noEmit". How do you run that named script with Bun?

- A. bun run check
- B. bun add check
- C. bun build check
- D. bun remove check

**Answer:** A. bun run check

**Why:** The name after run selects the manifest script.

### 6. Choose one answer.

You clone a project containing package.json and bun.lock. Which command installs its declared dependencies?

- A. bun install
- B. bun test
- C. bun init
- D. bun build

**Answer:** A. bun install

**Why:** Installation uses the manifest and existing resolution.

### 7. Choose one answer.

Which command records zod as a normal project dependency?

- A. bunx zod
- B. bun test zod
- C. bun run zod
- D. bun add zod

**Answer:** D. bun add zod

**Why:** Adding a package updates the project dependency declaration.

### 8. Choose one answer.

You no longer need a direct dependency named lodash. Which command updates the project to remove it?

- A. bun run lodash
- B. bun remove lodash
- C. bun build lodash
- D. bunx lodash

**Answer:** B. bun remove lodash

**Why:** Removal updates the dependency list and resolution.

### 9. Choose one answer.

Which modern Bun file should a team commit to share its resolved dependency versions?

- A. node_modules/.cache
- B. dist/index.js
- C. .env.local
- D. bun.lock

**Answer:** D. bun.lock

**Why:** The lockfile records dependency resolution for future installs.

### 10. Choose one answer.

Why can two installations resolve different versions when only a range such as ^1.2.0 is shared?

- A. The package name selects the Python version
- B. A range pins the oldest release
- C. The manifest records every transitive version exactly
- D. Several versions can satisfy the range

**Answer:** D. Several versions can satisfy the range

**Why:** A lockfile records which versions the resolver selected.

### 11. Choose one answer.

You want to invoke a package executable once without adding a project dependency. Which Bun command fits?

- A. bun add
- B. bun init
- C. bunx
- D. bun remove

**Answer:** C. bunx

**Why:** bunx resolves and runs package executables.

### 12. Choose one answer.

Which command launches Bun’s built-in test runner?

- A. bun test
- B. bun build
- C. bun init
- D. bun install

**Answer:** A. bun test

**Why:** The test runner discovers test files and reports assertion results.

### 13. Choose one answer.

Which file name follows Bun’s default test-discovery conventions?

- A. score.styles.ts
- B. score.test.ts
- C. score.config.ts
- D. score.types.ts

**Answer:** B. score.test.ts

**Why:** The .test.ts suffix identifies a TypeScript test module.

### 14. Choose one answer.

In a Bun test, which assertion verifies that the numeric result equals 4?

- A. expect(result).toBeUndefined()
- B. expect(result).toBe("4")
- C. expect(result).toBe(4)
- D. expect(result).toBe(false)

**Answer:** C. expect(result).toBe(4)

**Why:** toBe uses identity-style equality and distinguishes numbers from strings.

### 15. Choose one answer.

A file containing a TypeScript type error still runs in Bun. Which check should CI add?

- A. bun init
- B. bun remove typescript
- C. bun run --watch app.ts
- D. tsc --noEmit

**Answer:** D. tsc --noEmit

**Why:** Bun can transpile TypeScript for execution. The compiler can check types without emitting files.

### 16. Choose one answer.

Which command bundles src/app.ts into the directory dist?

- A. bun build src/app.ts --outdir dist
- B. bun test src/app.ts
- C. bun run src/app.ts
- D. bun add src/app.ts

**Answer:** A. bun build src/app.ts --outdir dist

**Why:** The build command invokes the bundler and --outdir selects the output directory.

### 17. Choose one answer.

While editing a server, which command reruns it when a watched source file changes?

- A. bun add server.ts
- B. bun --watch server.ts
- C. bun remove server.ts
- D. bun init server.ts

**Answer:** B. bun --watch server.ts

**Why:** Watch mode restarts execution after relevant file changes.

### 18. Choose one answer.

Which API starts a Bun HTTP server with a request handler?

- A. Bun.env
- B. Bun.serve
- C. Bun.file
- D. Bun.write

**Answer:** B. Bun.serve

**Why:** Pass a configuration object containing a fetch handler to Bun.serve.

### 19. Choose one answer.

Inside Bun.serve, what does the fetch handler’s request parameter represent?

- A. An outgoing response body
- B. A file containing server logs
- C. A resolved package manifest
- D. The incoming HTTP request

**Answer:** D. The incoming HTTP request

**Why:** The handler can inspect the request URL, method and headers.

### 20. Choose one answer.

Which value can a Bun.serve fetch handler return directly for a plain-text success response?

- A. new Response("OK")
- B. new Request("https://example.com")
- C. A package.json scripts object
- D. Bun.env

**Answer:** A. new Response("OK")

**Why:** A Response supplies the HTTP response sent to the caller.

### 21. Choose one answer.

What does Bun.file("scores.txt") create before you read its contents?

- A. A file reference
- B. An HTTP listener
- C. A parsed JSON array
- D. A string containing all the text

**Answer:** A. A file reference

**Why:** The BunFile object exposes methods for reading its data.

### 22. Choose one answer.

Which expression reads the contents of scores.txt as text?

- A. await Bun.write("scores.txt", "")
- B. await Bun.file("scores.txt").text()
- C. new Response("scores.txt").status
- D. Bun.env["scores.txt"]

**Answer:** B. await Bun.file("scores.txt").text()

**Why:** The text method resolves to the file’s decoded contents.

### 23. Choose one answer.

Which call writes the string done into status.txt?

- A. new Response("done")
- B. Bun.file("done").text()
- C. await Bun.write("status.txt", "done")
- D. Bun.env.status = "done"

**Answer:** C. await Bun.write("status.txt", "done")

**Why:** Bun.write takes a destination and the data to write.

### 24. Choose one answer.

A deployment sets an environment variable called PORT. Which expression reads it in Bun?

- A. Bun.env.PORT
- B. Bun.serve.PORT
- C. Bun.write.PORT
- D. Bun.file("PORT").size

**Answer:** A. Bun.env.PORT

**Why:** Bun.env exposes process environment variables, including values supplied through supported env files.

### 25. Choose one answer.

A package claims to support Node.js. What is the best way to decide if it works for this Bun project?

- A. Rename the package from .js to .ts
- B. Commit a lockfile as proof of runtime compatibility
- C. Check its required APIs and run the relevant tests under Bun
- D. Assume every Node API behaves identically

**Answer:** C. Check its required APIs and run the relevant tests under Bun

**Why:** Bun supports many Node APIs. Compatibility depends on the features the package exercises.

## Tailwind CSS

### 26. Choose one answer.

Which utility changes text to the red-600 color?

- A. bg-red-600
- B. border-red-600
- C. text-red-600
- D. ring-red-600

**Answer:** C. text-red-600

**Why:** The text color utility targets the foreground.

### 27. Choose one answer.

A notice needs red text on a white surface. Which pair targets both?

- A. text-red-600 border-white
- B. text-red-600 bg-white
- C. bg-red-600 text-white
- D. border-red-600 bg-white

**Answer:** B. text-red-600 bg-white

**Why:** Text and background colors are independent properties.

### 28. Choose one answer.

Which utility applies padding on all four sides?

- A. m-4
- B. p-4
- C. gap-4
- D. px-4

**Answer:** B. p-4

**Why:** The p prefix applies internal spacing on both axes.

### 29. Choose one answer.

You want space between grid cells without adding padding around the outside. Which utility fits?

- A. gap-4
- B. rounded
- C. mx-auto
- D. p-4

**Answer:** A. gap-4

**Why:** Grid gap creates gutters between tracks.

### 30. Choose one answer.

Which pair creates a three-column grid?

- A. flex grid-cols-3
- B. block grid-rows-3
- C. grid grid-rows-3
- D. grid grid-cols-3

**Answer:** D. grid grid-cols-3

**Why:** One class enables grid layout and the other defines its column tracks.

### 31. Choose one answer.

A block already has a constrained width. Which utility centers it horizontally in the usual horizontal writing mode?

- A. mx-auto
- B. text-center
- C. my-auto
- D. items-center

**Answer:** A. mx-auto

**Why:** Auto inline margins share the available horizontal space.

### 32. Choose one answer.

A horizontal flex row has extra height. Which utility centers its items vertically?

- A. text-center
- B. items-center
- C. justify-center
- D. mx-auto

**Answer:** B. items-center

**Why:** align-items controls alignment on the cross axis.

### 33. Choose one answer.

A flex container uses flex-col. Which utility centers its items along its vertical main axis?

- A. text-center
- B. self-start
- C. justify-center
- D. items-center

**Answer:** C. justify-center

**Why:** justify-content follows the main axis selected by flex-direction.

### 34. Choose one answer.

Which utility rounds a card’s corners?

- A. shadow
- B. border
- C. rounded
- D. p-4

**Answer:** C. rounded

**Why:** Rounding comes from border-radius.

### 35. Choose one answer.

Which utility adds a box shadow to a card?

- A. shadow
- B. rounded
- C. border
- D. font-bold

**Answer:** A. shadow

**Why:** A shadow paints outside or around the box without taking layout space.

### 36. Choose one answer.

Which class removes an element’s layout box?

- A. invisible
- B. opacity-0
- C. hidden
- D. sr-only

**Answer:** C. hidden

**Why:** hidden applies display: none.

### 37. Choose one answer.

A hidden answer should leave a blank space of the same size. Which class specifically sets visibility: hidden?

- A. invisible
- B. block
- C. hidden
- D. opacity-100

**Answer:** A. invisible

**Why:** The box keeps its layout dimensions while its contents are hidden.

### 38. Choose one answer.

Below the default md breakpoint, what width does w-full md:w-1/2 give an element?

- A. 50%
- B. The md breakpoint width
- C. 100%
- D. Zero

**Answer:** C. 100%

**Why:** The unprefixed width applies before the medium-width media query matches.

### 39. Choose one answer.

Above md, which width applies to w-full md:w-1/2 with no later overrides?

- A. 100%
- B. 50%
- C. A fixed pixel width
- D. One half of the viewport in all layouts

**Answer:** B. 50%

**Why:** The responsive width sets 50% of the relevant containing block.

### 40. Choose one answer.

You want stacked items on small screens and a row from md upward. Which classes express that?

- A. flex flex-col md:flex-row
- B. flex-col md:grid-cols-2
- C. flex flex-row md:flex-col
- D. grid md:grid-rows-2

**Answer:** A. flex flex-col md:flex-row

**Why:** The base direction is column. The breakpoint changes the direction to row.

### 41. Choose one answer.

Which utility expresses an exact width of 37 pixels?

- A. w-37%
- B. w-[37px]
- C. width(37)
- D. px-37

**Answer:** B. w-[37px]

**Why:** Bracket notation accepts an arbitrary supported CSS value.

### 42. Choose one answer.

Which variant applies a red background on pointer hover?

- A. hover:bg-red-600
- B. dark:bg-red-600
- C. md:bg-red-600
- D. focus-visible:bg-red-600

**Answer:** A. hover:bg-red-600

**Why:** The hover variant targets the hover state on devices that support it.

### 43. Choose one answer.

A keyboard user needs a visible focus ring on a button. Which class targets that state?

- A. motion-reduce:ring-2
- B. hover:ring-2
- C. focus-visible:ring-2
- D. md:ring-2

**Answer:** C. focus-visible:ring-2

**Why:** The focus-visible pseudo-class follows the browser’s focus indicator heuristics.

### 44. Choose one answer.

Which variant responds to the user’s reduced-motion preference?

- A. dark:
- B. hover:
- C. motion-reduce:
- D. md:

**Answer:** C. motion-reduce:

**Why:** It matches the prefers-reduced-motion media feature.

### 45. Choose one answer.

Which variant applies a utility when the configured dark-mode condition is active?

- A. dark:
- B. focus:
- C. motion-safe:
- D. lg:

**Answer:** A. dark:

**Why:** Dark-mode configuration determines whether that condition follows a media query or selector.

### 46. Choose one answer.

Which utility is designed to put vertical spacing between sibling children in a simple stack?

- A. mx-4
- B. w-4
- C. py-4
- D. space-y-4

**Answer:** D. space-y-4

**Why:** The space-y utility applies spacing between children of the container.

### 47. Choose one answer.

A narrow single-line label should show an ellipsis when text overflows. Which utility combines the relevant properties?

- A. text-center
- B. overflow-visible
- C. truncate
- D. whitespace-normal

**Answer:** C. truncate

**Why:** truncate combines clipping, a single unwrapped line, and text-overflow: ellipsis.

### 48. Choose one answer.

In the guide’s Tailwind v3 terminology, when would you use break-words?

- A. To force all text onto one line
- B. To let a long word wrap inside a narrow box
- C. To center a constrained block
- D. To hide the entire element

**Answer:** B. To let a long word wrap inside a narrow box

**Why:** In v3, break-words sets overflow-wrap: break-word. The v4 documentation names this utility wrap-break-word.

### 49. Choose one answer.

What does @apply do inside a Tailwind-processed CSS rule?

- A. Creates an HTML class attribute on every element
- B. Chooses a color scheme at runtime
- C. Incorporates declarations from selected utilities
- D. Installs a package

**Answer:** C. Incorporates declarations from selected utilities

**Why:** It lets a CSS rule reuse existing utility styles.

### 50. Choose one answer.

A mobile menu should occupy no space below md and become a flex container at md. Which classes work?

- A. hidden md:items-center
- B. flex md:hidden
- C. hidden md:flex
- D. invisible md:flex

**Answer:** C. hidden md:flex

**Why:** The responsive display utility overrides the base hidden display when the breakpoint matches.

## TypeScript

### 51. Choose one answer.

An unannotated function parameter would silently have type any. Which compiler option reports that implicit type?

- A. strictNullChecks
- B. noImplicitAny
- C. noEmit
- D. resolveJsonModule

**Answer:** B. noImplicitAny

**Why:** noImplicitAny reports implicit any in cases like an untyped parameter. A declaration such as nameTag: string supplies an explicit type.

### 52. Choose one answer.

What type is inferred for the standalone declaration const active = true?

- A. unknown
- B. The literal type false
- C. The literal type true
- D. string

**Answer:** C. The literal type true

**Why:** A const initialized with a primitive literal can keep that precise literal type.

### 53. Choose one answer.

A value is declared unknown. Which step permits calling its string method toUpperCase safely?

- A. Check typeof value === "string"
- B. Assign it to any and assume success
- C. Mark the variable readonly
- D. Check only that value is truthy

**Answer:** A. Check typeof value === "string"

**Why:** A runtime type guard narrows unknown to string in the guarded branch.

### 54. Choose one answer.

Why can a misspelled method call on a value typed any pass type checking?

- A. any disables many checks on operations involving that value
- B. The compiler creates missing methods
- C. any automatically validates method names
- D. All methods exist on JavaScript objects

**Answer:** A. any disables many checks on operations involving that value

**Why:** An operation allowed by any can still fail when it runs.

### 55. Choose one answer.

Which return type says callers should ignore a function’s result?

- A. unknown[]
- B. void
- C. Promise<string>
- D. never

**Answer:** B. void

**Why:** void describes a function type with no useful returned value for its caller.

### 56. Choose one answer.

An explicitly annotated function always throws and cannot complete normally. Which return type captures that?

- A. null
- B. false
- C. undefined
- D. never

**Answer:** D. never

**Why:** never expresses that there is no normal return value.

### 57. Choose one answer.

Which assignment is valid for a variable declared string | number?

- A. Assigning 42
- B. Assigning true
- C. Assigning an empty object
- D. Assigning an array of strings

**Answer:** A. Assigning 42

**Why:** A union permits a value from any member type.

### 58. Choose one answer.

A shape union has variants {kind:"circle", radius:number} and {kind:"square", side:number}. Which check permits reading radius?

- A. typeof shape === "object"
- B. shape.kind === "circle"
- C. shape.kind === "square"
- D. Boolean(shape)

**Answer:** B. shape.kind === "circle"

**Why:** The literal kind discriminates between the object shapes.

### 59. Choose one answer.

What does nickname?: string allow when constructing an object?

- A. Supplying any type as nickname
- B. Omitting nickname
- C. Omitting every other required field
- D. Treating nickname as always present when read

**Answer:** B. Omitting nickname

**Why:** An optional property may be absent.

### 60. Choose one answer.

What protection does readonly id: number give through that typed reference?

- A. The compiler rejects an assignment to id
- B. The property is removed from emitted objects
- C. The JavaScript object is frozen recursively
- D. Its numeric value is encrypted

**Answer:** A. The compiler rejects an assignment to id

**Why:** readonly restricts writes through the type during checking.

### 61. Choose one answer.

Two compatible interface declarations with the same name are in the same scope. What can happen?

- A. The second always replaces the first
- B. Their members merge
- C. They become an array
- D. Both declarations create runtime classes

**Answer:** B. Their members merge

**Why:** TypeScript supports interface declaration merging when members are compatible.

### 62. Choose one answer.

Why declare identity<T>(x: T): T instead of identity(x: any): any?

- A. The generic performs runtime validation
- B. The caller must always supply a type argument
- C. The result type stays tied to the argument type
- D. The function must clone x

**Answer:** C. The result type stays tied to the argument type

**Why:** T preserves the input-output type relationship and can often be inferred.

### 63. Choose one answer.

For type Player = {id: number, name: string}, what is keyof Player?

- A. The union of "id" and "name"
- B. An array of runtime keys
- C. The union of number and string
- D. A Player instance

**Answer:** A. The union of "id" and "name"

**Why:** keyof produces a type representing permitted property names.

### 64. Choose one answer.

In type Config = typeof settings, what does typeof do?

- A. Freezes settings
- B. Uses the static type of the existing value settings
- C. Returns the runtime text "object"
- D. Creates a deep copy of settings

**Answer:** B. Uses the static type of the existing value settings

**Why:** In a type position, typeof refers to the type of a declared value.

### 65. Choose one answer.

Which operator checks an expression against a target type while retaining useful inferred detail?

- A. await
- B. keyof
- C. instanceof
- D. satisfies

**Answer:** D. satisfies

**Why:** satisfies checks compatibility without simply annotating the result as the entire target type.

### 66. Choose one answer.

An API returns arbitrary JSON and a developer writes data as Player. What runtime guarantee did that add?

- A. Conversion of the id field to a number
- B. None about whether the fields match Player
- C. A required check of every property
- D. Construction of a Player instance

**Answer:** B. None about whether the fields match Player

**Why:** Type assertions are erased. Validate external input when runtime shape matters.

### 67. Choose one answer.

Which built-in utility makes every top-level property of Player optional for a patch payload?

- A. Partial<Player>
- B. Readonly<Player>
- C. Required<Player>
- D. NonNullable<Player>

**Answer:** A. Partial<Player>

**Why:** Partial changes the optionality of the properties.

### 68. Choose one answer.

Which utility makes optional properties required on a resulting type?

- A. Partial<T>
- B. Readonly<T>
- C. Required<T>
- D. Awaited<T>

**Answer:** C. Required<T>

**Why:** Required removes optional property modifiers.

### 69. Choose one answer.

Which utility gives a view of an object type whose top-level properties cannot be reassigned through that view?

- A. Required<T>
- B. Record<string, T>
- C. Partial<T>
- D. Readonly<T>

**Answer:** D. Readonly<T>

**Why:** Readonly applies readonly to the properties at the type level.

### 70. Choose one answer.

A public type should contain only id and name from Player. Which utility directly selects those keys?

- A. Pick<Player, "id" | "name">
- B. Partial<Player>
- C. Omit<Player, "id" | "name">
- D. Readonly<Player>

**Answer:** A. Pick<Player, "id" | "name">

**Why:** Pick retains the specified keys and their property types.

### 71. Choose one answer.

Which utility builds a type containing all User properties except password?

- A. Pick<User, "password">
- B. Required<User>
- C. Partial<User>
- D. Omit<User, "password">

**Answer:** D. Omit<User, "password">

**Why:** Omit removes specified keys from the resulting type.

### 72. Choose one answer.

You need exactly the keys home and away in a typed score object, both holding numbers. Which type requires both?

- A. [string, number]
- B. Partial<Record<"home" | "away", number>>
- C. Record<"home" | "away", number>
- D. number[]

**Answer:** C. Record<"home" | "away", number>

**Why:** Record maps each key in the union to the specified value type.

### 73. Choose one answer.

With strictNullChecks on, what is NonNullable<string | null | undefined>?

- A. string
- B. never
- C. null
- D. undefined

**Answer:** A. string

**Why:** NonNullable removes null and undefined from the union.

### 74. Choose one answer.

What is Awaited<Promise<number>>?

- A. number[]
- B. void
- C. number
- D. Promise<number>

**Answer:** C. number

**Why:** Awaited models the type produced by awaiting the promise.

### 75. Choose one answer.

Which declaration preserves the order and literal values of ["home", 2] as a readonly tuple?

- A. let entry = ["home", 2]
- B. const entry: unknown = ["home", 2]
- C. const entry: (string | number)[] = ["home", 2]
- D. const entry = ["home", 2] as const

**Answer:** D. const entry = ["home", 2] as const

**Why:** A const assertion preserves the literals and gives the array a readonly tuple type.

## React

### 76. Choose one answer.

A Scoreboard receives homeScore as a prop. Who should update the value supplied to it?

- A. The CSS module
- B. The component that owns the score state
- C. The browser by editing the JSX
- D. The Scoreboard by assigning props.homeScore

**Answer:** B. The component that owns the score state

**Why:** A parent can pass a new value on a later render. The child treats its props as read-only.

### 77. Choose one answer.

What does children contain in <Panel><Score /></Panel>?

- A. The nested Score element passed to Panel
- B. The document body
- C. Panel’s internal state
- D. The parent’s key

**Answer:** A. The nested Score element passed to Panel

**Why:** React passes nested JSX as the children prop.

### 78. Choose one answer.

A click handler calls setCount(count + 1), then immediately reads count in that same handler. Which value does it read?

- A. A promise for the next count
- B. The guaranteed next count
- C. The current render’s count
- D. Always zero

**Answer:** C. The current render’s count

**Why:** The handler closes over the state snapshot from its render.

### 79. Choose one answer.

Starting at 0, a handler calls setN(n => n + 1) twice. What is the next committed value?

- A. 1
- B. 4
- C. 0
- D. 2

**Answer:** D. 2

**Why:** React applies each updater to the pending value produced by the previous one.

### 80. Choose one answer.

Which expression immutably appends newMatch to an array held in state?

- A. setMatches(matches.push(newMatch))
- B. matches.push(newMatch)
- C. matches = newMatch
- D. setMatches(prev => [...prev, newMatch])

**Answer:** D. setMatches(prev => [...prev, newMatch])

**Why:** Creating a new array provides a new reference while retaining earlier entries.

### 81. Choose one answer.

A player object in state needs a new name while keeping its other fields. Which updater fits?

- A. setPlayer(p => ({...p, name: "Devon"}))
- B. setPlayer(p => p.name = "Devon")
- C. setPlayer({name: "Devon"})
- D. player.name = "Devon"

**Answer:** A. setPlayer(p => ({...p, name: "Devon"}))

**Why:** The spread copies the previous fields and the later name overrides that property.

### 82. Choose one answer.

Two sibling controls must display the same selected match. Where should shared state normally live?

- A. Inside each button’s key
- B. In a new variable inside each render
- C. Separately in both siblings with independent defaults
- D. Their nearest common owner, passed down as props

**Answer:** D. Their nearest common owner, passed down as props

**Why:** Lifting state gives both children a single source of truth.

### 83. Choose one answer.

A list can be reordered and each row has local state. Which key is best?

- A. Math.random() on every render
- B. The current render time
- C. The row’s stable database ID
- D. Its current array index

**Answer:** C. The row’s stable database ID

**Why:** Stable identity lets React associate each row with its state after reordering.

### 84. Choose one answer.

A parent writes <Row key={player.id} />. How should Row receive the ID as ordinary input too?

- A. Read props.key inside Row
- B. Read key from useState automatically
- C. Pass an additional id={player.id} prop
- D. Convert key to a CSS selector

**Answer:** C. Pass an additional id={player.id} prop

**Why:** React reserves key for reconciliation.

### 85. Choose one answer.

Which pair makes a text input controlled by React state?

- A. placeholder={name} and a click handler
- B. key={name} and a ref only
- C. defaultValue alone and no handler
- D. value={name} and an onChange that updates name

**Answer:** D. value={name} and an onChange that updates name

**Why:** The state supplies the displayed value and the handler records edits.

### 86. Choose one answer.

Which task belongs in useEffect?

- A. Reading a prop while rendering text
- B. Synchronizing a connection with the currently displayed room
- C. Choosing a list item’s stable ID
- D. Adding two numbers for display

**Answer:** B. Synchronizing a connection with the currently displayed room

**Why:** An effect synchronizes React state or props with an external system.

### 87. Choose one answer.

An effect reads the reactive roomId prop. What should its dependency list include?

- A. Only the original room’s string literal
- B. Only the cleanup function
- C. roomId
- D. Only document.body

**Answer:** C. roomId

**Why:** Changing roomId should resynchronize the external connection.

### 88. Choose one answer.

When roomId changes, in what order does React handle an existing connection effect?

- A. Clean up the old connection, then set up the new one
- B. Only clean up if the browser reloads
- C. Run cleanup during render before reading props
- D. Set up the new one and never clean up

**Answer:** A. Clean up the old connection, then set up the new one

**Why:** React invokes the previous cleanup before running setup with changed dependencies.

### 89. Choose one answer.

A component may be rendered more than once. Which implementation keeps its render pure?

- A. Calculate the heading from props and return null when it should be hidden
- B. Write the current score to localStorage during render
- C. Append the player to a prop array during render
- D. Subscribe to window events directly in the render body

**Answer:** A. Calculate the heading from props and return null when it should be hidden

**Why:** A render can derive JSX or return null. External subscriptions belong in an effect with cleanup on unmount.

### 90. Choose one answer.

A timeout ID must survive renders. Changing it should not redraw the screen. Which hook fits?

- A. useContext
- B. useState
- C. useId
- D. useRef

**Answer:** D. useRef

**Why:** A ref object persists and writes to current do not schedule renders.

### 91. Choose one answer.

A button should focus an input after it appears. How can React access its DOM node?

- A. Use its React key as a DOM node
- B. Assign the input to props
- C. Read children.current during the first render
- D. Attach a ref to the input and use ref.current after commit

**Answer:** D. Attach a ref to the input and use ref.current after commit

**Why:** React assigns the DOM node to the ref during commit.

### 92. Choose one answer.

Which hook reads the nearest matching context provider’s value?

- A. useMemo
- B. useReducer
- C. useContext
- D. useId

**Answer:** C. useContext

**Why:** Context consumers obtain the value supplied above them in the tree.

### 93. Choose one answer.

Which hook pairs state with a dispatch function for named actions?

- A. useCallback
- B. useEffect
- C. useReducer
- D. useRef

**Answer:** C. useReducer

**Why:** A reducer computes the next state from the previous state and action.

### 94. Choose one answer.

Which hook can reuse the result of an expensive filtering calculation while dependencies stay equal?

- A. useEffect
- B. useId
- C. useContext
- D. useMemo

**Answer:** D. useMemo

**Why:** Memoization can avoid recomputing the filtered value on unrelated renders.

### 95. Choose one answer.

A memoized child receives a callback prop. Which hook can stabilize the callback reference?

- A. useReducer
- B. useId
- C. useCallback
- D. useContext

**Answer:** C. useCallback

**Why:** useCallback can return the same function reference across renders with unchanged dependencies.

### 96. Choose one answer.

Two components call a custom useCounter hook, each using its own useState. What do they share?

- A. The same DOM element
- B. A single counter value automatically
- C. The counter logic, with separate state per call
- D. A single render cycle forever

**Answer:** C. The counter logic, with separate state per call

**Why:** Custom hooks reuse logic. Sharing the value itself requires shared ownership.

### 97. Choose one answer.

Which hook generates an ID suitable for linking a label to its input?

- A. useReducer
- B. useMemo
- C. useEffect
- D. useId

**Answer:** D. useId

**Why:** useId supports stable accessibility relationships across renders.

### 98. Choose one answer.

A component should render two siblings without introducing an extra DOM element. What should it return?

- A. A new div wrapper
- B. A context value
- C. A useRef object
- D. A Fragment

**Answer:** D. A Fragment

**Why:** A Fragment groups JSX children without adding a wrapper node.

### 99. Choose one answer.

A development build runs an extra effect setup and cleanup cycle under root StrictMode. What should you inspect?

- A. Whether the state must be moved into global variables
- B. Whether effects should mutate props
- C. Whether setup and cleanup correctly mirror each other
- D. Whether production promises that same extra cycle

**Answer:** C. Whether setup and cleanup correctly mirror each other

**Why:** StrictMode exercises cleanup behavior to reveal bugs during development.

### 100. Choose one answer.

Which pairing handles a supported pending render and a descendant render error, respectively?

- A. Suspense fallback and an error boundary
- B. useRef and StrictMode
- C. Error boundary and useMemo
- D. useEffect and Suspense

**Answer:** A. Suspense fallback and an error boundary

**Why:** Suspense can display a pending fallback. Error boundaries handle errors thrown while rendering descendants.

## Next.js App Router

### 101. Choose one answer.

Which file makes app/matches a publicly accessible page at /matches?

- A. app/matches/layout.tsx alone
- B. app/matches/page.tsx
- C. app/matches/loading.tsx alone
- D. app/matches/template.tsx alone

**Answer:** B. app/matches/page.tsx

**Why:** The page convention defines the UI for a route.

### 102. Choose one answer.

Which pairing correctly identifies the route and a locally scoped stylesheet for app/teams/archive/page.tsx?

- A. /teams/archive and archive.module.css
- B. /app/teams/archive and globals.css
- C. /archive/teams and layout.tsx
- D. /teams/archive/page and archive.css

**Answer:** A. /teams/archive and archive.module.css

**Why:** Folders beneath app define URL segments. CSS Modules use the .module.css suffix to scope their class names.

### 103. Choose one answer.

Which file should supply a persistent sidebar shared by routes beneath app/dashboard?

- A. app/dashboard/loading.tsx
- B. app/dashboard/layout.tsx
- C. app/dashboard/not-found.tsx
- D. app/dashboard/error.tsx

**Answer:** B. app/dashboard/layout.tsx

**Why:** A layout wraps the child routes and can preserve state across navigation.

### 104. Choose one answer.

Which elements belong in an App Router root layout?

- A. form and fieldset
- B. dialog and summary
- C. html and body
- D. table and caption

**Answer:** C. html and body

**Why:** The root layout defines the outer document structure.

### 105. Choose one answer.

Which folder under app/matches captures the segment 42 from /matches/42 as id?

- A. @id
- B. id
- C. (id)
- D. [id]

**Answer:** D. [id]

**Why:** Square brackets create a dynamic segment.

### 106. Choose one answer.

What is the URL of app/(marketing)/about/page.tsx?

- A. /(marketing)/about
- B. /about/marketing
- C. /marketing/about
- D. /about

**Answer:** D. /about

**Why:** Parenthesized route groups organize files without adding a URL segment.

### 107. Choose one answer.

A shared wrapper should remount when its segment gets a new template instance during navigation. Which convention fits?

- A. default.tsx
- B. page.css
- C. layout.tsx
- D. template.tsx

**Answer:** D. template.tsx

**Why:** A template receives a distinct key for the relevant segment, allowing its child state to reset.

### 108. Choose one answer.

Which file supplies a route-segment fallback while page content is loading?

- A. default.tsx
- B. error.tsx
- C. not-found.tsx
- D. loading.tsx

**Answer:** D. loading.tsx

**Why:** The loading convention sets up Suspense fallback UI.

### 109. Choose one answer.

Which file defines a segment error boundary for failures in child content?

- A. template.tsx
- B. default.tsx
- C. error.tsx
- D. loading.tsx

**Answer:** C. error.tsx

**Why:** The error convention provides recovery UI and its component uses a client boundary.

### 110. Choose one answer.

A route calls notFound() when a match ID is missing. Which file convention supplies the missing-resource UI?

- A. not-found.tsx
- B. default.tsx
- C. error.tsx
- D. loading.tsx

**Answer:** A. not-found.tsx

**Why:** The not-found convention handles this route outcome.

### 111. Choose one answer.

Which folder names a parallel route slot called stats?

- A. stats.json
- B. [stats]
- C. (stats)
- D. @stats

**Answer:** D. @stats

**Why:** A folder beginning with @ identifies a named slot passed to a layout.

### 112. Choose one answer.

On a hard reload, a parallel slot has no matching page for the URL. Which file can supply its fallback?

- A. template.tsx
- B. metadata.tsx
- C. loading.tsx
- D. default.tsx

**Answer:** D. default.tsx

**Why:** default supplies fallback content for an unmatched slot when its active state cannot be recovered.

### 113. Choose one answer.

Which export enumerates dynamic segment values to generate ahead of time?

- A. generateStaticParams
- B. useSearchParams
- C. generateMetadata
- D. useParams

**Answer:** A. generateStaticParams

**Why:** It returns parameter objects for the dynamic route.

### 114. Choose one answer.

Without a client directive or an inherited client boundary, what kind of component is an App Router page by default?

- A. Parallel slot
- B. Client Component
- C. Error boundary
- D. Server Component

**Answer:** D. Server Component

**Why:** App Router pages and layouts default to Server Components.

### 115. Choose one answer.

Where does the "use client" directive belong in a module establishing a client boundary?

- A. Inside the first click handler
- B. At the top before imports
- C. After the default export
- D. In a CSS Module

**Answer:** B. At the top before imports

**Why:** It is a module directive that defines an entry point into client code.

### 116. Choose one answer.

A page reads server data and contains one interactive favorite button. Where is the narrowest useful client boundary?

- A. In the root document only
- B. In every ancestor layout
- C. In the database module
- D. In the button component that needs state and events

**Answer:** D. In the button component that needs state and events

**Why:** The server-rendered page can include an interactive client child.

### 117. Choose one answer.

Which built-in component is intended for ordinary internal navigation with client-side transitions?

- A. Link from next/link
- B. Script from next/script
- C. A Suspense fallback
- D. Image from next/image

**Answer:** A. Link from next/link

**Why:** Link renders an anchor and integrates with the App Router’s navigation system.

### 118. Choose one answer.

After a successful client-side form save, which hook exposes push("/matches")?

- A. useRouter from next/navigation
- B. useParams from next/navigation
- C. useSearchParams from next/navigation
- D. usePathname from next/navigation

**Answer:** A. useRouter from next/navigation

**Why:** The App Router’s useRouter provides imperative navigation methods.

### 119. Choose one answer.

A navigation link points to /matches/42. For the URL /matches/42?tab=stats, which client value and attribute can mark the current page?

- A. useParams() returns the full URL, so set aria-hidden="true"
- B. usePathname() returns /matches/42, so set aria-current="page" on that link
- C. useSearchParams() returns /matches/42, so set aria-current="step"
- D. useRouter() returns the title, so set aria-pressed="true"

**Answer:** B. usePathname() returns /matches/42, so set aria-current="page" on that link

**Why:** Compare the link target with the pathname, which excludes the query string. aria-current identifies the active link to assistive technology.

### 120. Choose one answer.

At /matches?team=blue, which hook lets client code read get("team")?

- A. useParams
- B. useRouter().push
- C. useSearchParams
- D. usePathname

**Answer:** C. useSearchParams

**Why:** Search parameters come from the URL query string.

### 121. Choose one answer.

Which Client Component hook reads the value captured by the dynamic [slug] segment?

- A. useParams
- B. useId
- C. useSearchParams alone
- D. usePathname().get

**Answer:** A. useParams

**Why:** Dynamic path parameters are available as properties of the params object.

### 122. Choose one answer.

Which combination handles an informative team photo and loads a project font using Next.js tooling?

- A. next/font for the image and next/image for the font
- B. next/image with meaningful alt and next/font
- C. next/script for both assets
- D. next/link with title and next/router

**Answer:** B. next/image with meaningful alt and next/font

**Why:** Image supports sizing and loading behavior. next/font provides font optimization and self-hosting.

### 123. Choose one answer.

You put crest.svg in the project’s public directory. With no base path configured, which URL serves it?

- A. /app/public/crest.svg
- B. /public/crest.svg
- C. /crest.svg
- D. /static/public/crest.svg

**Answer:** C. /crest.svg

**Why:** Files in public are addressed relative to the site root.

### 124. Choose one answer.

Which export computes a page title using route-specific data in a Server Component module?

- A. useSearchParams
- B. generateMetadata
- C. default.tsx
- D. generateStaticParams

**Answer:** B. generateMetadata

**Why:** Use generateMetadata for dynamic metadata or a metadata object for static values.

### 125. Choose one answer.

The server rendered “Home” but the first client render displays “Away” in the same heading. What problem can this cause?

- A. A hydration mismatch
- B. A package lock conflict
- C. An unmatched parallel slot
- D. A TypeScript declaration merge

**Answer:** A. A hydration mismatch

**Why:** Hydration expects the initial client output to agree with the server-rendered HTML.

## TanStack Query v5

### 126. Choose one answer.

Which state is the clearest candidate for TanStack Query?

- A. The current DOM input ref
- B. A match record retrieved from a remote API
- C. Whether a local dropdown is open
- D. A draft keystroke before submission

**Answer:** B. A match record retrieved from a remote API

**Why:** Remote data has freshness, caching, and synchronization needs.

### 127. Choose one answer.

Which component makes a QueryClient available to descendant hooks?

- A. Suspense alone
- B. MutationCache
- C. QueryObserver
- D. QueryClientProvider

**Answer:** D. QueryClientProvider

**Why:** The provider supplies the client through React context.

### 128. Choose one answer.

A component needs the same QueryClient as the rest of the app. Which hook retrieves it?

- A. useMutation
- B. useQueryClient
- C. useQuery
- D. useInfiniteQuery

**Answer:** B. useQueryClient

**Why:** The hook reads the client associated with the surrounding provider.

### 129. Choose one answer.

Which hook is appropriate for reading and caching a player profile by ID?

- A. useId
- B. useReducer
- C. useMutation
- D. useQuery

**Answer:** D. useQuery

**Why:** A query describes a read using a key and a function that supplies the data.

### 130. Choose one answer.

A user clicks Save to submit an edited lineup. Which hook models this operation?

- A. useQueryClient alone
- B. useMutation
- C. useInfiniteQuery
- D. useIsFetching

**Answer:** B. useMutation

**Why:** Mutations represent operations such as creating or updating remote records.

### 131. Choose one answer.

A developer sees the wrong player after a route change. Which tool and key design help diagnose and fix cache collisions?

- A. Change gcTime and use the React component key alone
- B. Inspect CSS DevTools and use ["player"] for every player
- C. Inspect Git history and use [] for every player
- D. Inspect entries in Query Devtools and use ["player", playerId]

**Answer:** D. Inspect entries in Query Devtools and use ["player", playerId]

**Why:** Query Devtools expose cache entries and state. Separate IDs belong in separate query keys.

### 132. Choose one answer.

A standings endpoint depends on season and division. What belongs in the query key?

- A. Only the component’s React key
- B. Both season and division
- C. Only the endpoint’s constant name
- D. The most recent response time alone

**Answer:** B. Both season and division

**Why:** Variables that determine the requested data belong in its cache identity.

### 133. Choose one answer.

A fetch call returns an HTTP 500 response without rejecting. How should the query function signal failure?

- A. Set staleTime to zero
- B. Check response.ok and throw an error
- C. Return the error page as successful data
- D. Return the string "failed"

**Answer:** B. Check response.ok and throw an error

**Why:** The query function must throw or return a rejected promise for Query to observe failure. The retry option controls further attempts.

### 134. Choose one answer.

Which option controls how long successful data stays fresh before it becomes stale by time?

- A. staleTime
- B. gcTime
- C. retry
- D. select

**Answer:** A. staleTime

**Why:** Freshness influences when normal automatic refetch triggers apply.

### 135. Choose one answer.

A result was fetched 20 seconds ago with staleTime: 60000. It has not been invalidated. How is it classified?

- A. Pending
- B. Stale
- C. Garbage-collected
- D. Fresh

**Answer:** D. Fresh

**Why:** Twenty seconds is below the configured 60-second freshness interval.

### 136. Choose one answer.

After the last observer leaves, which v5 option controls retention of an inactive cached query?

- A. staleTime
- B. enabled
- C. retry
- D. gcTime

**Answer:** D. gcTime

**Why:** Garbage-collection timing applies to unused or inactive cached data.

### 137. Choose one answer.

A query has never completed, has no data, and its status is pending. Which flag is true?

- A. isSuccess
- B. isRefetchError
- C. isPending
- D. isError

**Answer:** C. isPending

**Why:** isPending corresponds to pending status.

### 138. Choose one answer.

A successful query displays old data during a background request. Which flag indicates the request is in flight?

- A. isError
- B. isFetching
- C. isPaused must be true
- D. isPending must be true

**Answer:** B. isFetching

**Why:** Fetch activity is separate from data availability. With ordinary defaults, refetchOnWindowFocus can trigger another request for stale active data.

### 139. Choose one answer.

A profile query needs a user ID that has not arrived yet. Which option can delay automatic execution?

- A. retry: true
- B. staleTime: 0
- C. gcTime: Infinity
- D. enabled: false until the ID exists

**Answer:** D. enabled: false until the ID exists

**Why:** Enable the query when its required input becomes available.

### 140. Choose one answer.

After a successful score change, what does invalidating matching ordinary active queries normally do?

- A. Changes their keys
- B. Deletes the entire cache
- C. Marks them stale and schedules active matches to refetch
- D. Permanently disables the queries

**Answer:** C. Marks them stale and schedules active matches to refetch

**Why:** Invalidation signals that cached results may be outdated.

### 141. Choose one answer.

You want to delete matching query entries from the cache. Which QueryClient method explicitly does this?

- A. prefetchQuery
- B. removeQueries
- C. invalidateQueries
- D. setQueryData

**Answer:** B. removeQueries

**Why:** Removal drops matching entries rather than flagging them for refresh.

### 142. Choose one answer.

A mutation returns the complete updated player. Which call can put it directly in that player’s cache entry?

- A. setQueryData
- B. invalidateQueries alone
- C. getQueryData alone
- D. removeQueries

**Answer:** A. setQueryData

**Why:** setQueryData writes data under the specified key.

### 143. Choose one answer.

Outside a component, you need data returned to the caller and cached by key. Which method fits?

- A. getMutationCache
- B. invalidateQueries
- C. removeQueries
- D. fetchQuery

**Answer:** D. fetchQuery

**Why:** fetchQuery resolves with data and uses the client’s cache and freshness rules.

### 144. Choose one answer.

Which mutation callback is used to apply an optimistic change before the server confirms it?

- A. onSettled
- B. onSuccess
- C. onError
- D. onMutate

**Answer:** D. onMutate

**Why:** The optimistic update makes a tentative result visible while the mutation proceeds.

### 145. Choose one answer.

An optimistic update failed. What should onError use to restore the previous list?

- A. The already-modified array as the only backup
- B. A snapshot saved before the optimistic change
- C. The value of retry alone
- D. A new unrelated query key

**Answer:** B. A snapshot saved before the optimistic change

**Why:** Saving prior cached data makes rollback possible.

### 146. Choose one answer.

Which mutation callback can invalidate a list after either success or failure?

- A. onError alone
- B. onSuccess alone
- C. onSettled
- D. onMutate alone

**Answer:** C. onSettled

**Why:** onSettled runs after either outcome and can trigger reconciliation.

### 147. Choose one answer.

For an infinite query, what should getNextPageParam return when there is no next page?

- A. The previous cursor again
- B. undefined
- C. The first page number again
- D. An empty page object as the next cursor

**Answer:** B. undefined

**Why:** An undefined next parameter indicates that further forward pages are unavailable.

### 148. Choose one answer.

While switching page numbers, which option can temporarily show the previous result as placeholder content?

- A. placeholderData using the previous data
- B. retryDelay alone
- C. removeQueries
- D. gcTime alone

**Answer:** A. placeholderData using the previous data

**Why:** Placeholder data can bridge the wait while the new key’s result arrives.

### 149. Choose one answer.

A player page is likely to open next. Which operation can warm its cache before navigation?

- A. removeQueries
- B. reset the QueryClient
- C. prefetchQuery
- D. clear

**Answer:** C. prefetchQuery

**Why:** Prefetching makes the data available ahead of the component that consumes it.

### 150. Choose one answer.

One component needs only the number of players from a cached array. Which option derives its observed value while retaining the full array in cache?

- A. refetchOnWindowFocus
- B. gcTime
- C. retry
- D. select

**Answer:** D. select

**Why:** select transforms data for that observer. Other consumers can still use the original cached data.

## shadcn/ui and accessibility

### 151. Choose one answer.

After using the shadcn CLI to add a component, where can a team typically customize its implementation?

- A. In the component source added to the project
- B. Only inside a compiled font file
- C. Only on a hosted rendering service
- D. Only in the browser’s developer tools

**Answer:** A. In the component source added to the project

**Why:** The project owns the added source, commonly under components/ui.

### 152. Choose one answer.

A copied example uses props your locally installed component does not accept. What should you inspect first?

- A. Only the screenshot dimensions
- B. The local component source and documentation for its version
- C. The production database schema
- D. The Git branch name

**Answer:** B. The local component source and documentation for its version

**Why:** Generated component APIs and underlying primitives can differ across versions.

### 153. Choose one answer.

Which component best fits a modal interaction in which a user edits a match name?

- A. Badge
- B. Dialog
- C. Tooltip
- D. Separator

**Answer:** B. Dialog

**Why:** A dialog supports a focused interaction with its own content and controls.

### 154. Choose one answer.

You want a settings panel that opens from the side of the screen. Which component matches that design?

- A. Table
- B. Sheet
- C. Badge
- D. HoverCard

**Answer:** B. Sheet

**Why:** A sheet is an edge panel for supplementary content or controls.

### 155. Choose one answer.

A row has an Actions button with Rename, Archive, and Duplicate commands. Which component fits?

- A. Select
- B. Progress
- C. Avatar
- D. DropdownMenu

**Answer:** D. DropdownMenu

**Why:** A dropdown menu presents commands the user can invoke.

### 156. Choose one answer.

A user must choose exactly one season from a list and keep that value in a field. Which component fits?

- A. Select
- B. Separator
- C. DropdownMenu of unrelated commands
- D. Tooltip

**Answer:** A. Select

**Why:** A select models a choice from a list of values.

### 157. Choose one answer.

Which pair is appropriate for a single-line team name and multiline scouting notes, respectively?

- A. Tooltip and Badge
- B. Tabs and Sheet
- C. Input and Textarea
- D. Textarea and Input

**Answer:** C. Input and Textarea

**Why:** Use a single-line input for the name and a multiline control for notes.

### 158. Choose one answer.

A successful save needs a brief, non-modal notification. Which pattern fits?

- A. Toast notification
- B. Full-page table
- C. Persistent tab list
- D. Blocking dialog

**Answer:** A. Toast notification

**Why:** A toast can briefly announce feedback. Use the notification component supported by the project’s version.

### 159. Choose one answer.

Which component expands and collapses labeled sections in an FAQ?

- A. Avatar
- B. Accordion
- C. Select
- D. Progress

**Answer:** B. Accordion

**Why:** Each accordion trigger controls its associated content.

### 160. Choose one answer.

A short supplemental description should appear on hover or keyboard focus of an already-named control. Which component fits?

- A. Toggle
- B. Card
- C. Table
- D. Tooltip

**Answer:** D. Tooltip

**Why:** Tooltips supply supporting descriptions. The trigger still needs its own accessible name.

### 161. Choose one answer.

A pointer user pauses over a player link to see a richer, optional profile preview. Which component fits?

- A. Skeleton
- B. HoverCard
- C. Badge
- D. Separator

**Answer:** B. HoverCard

**Why:** A hover card can preview richer supplementary content near a trigger.

### 162. Choose one answer.

Overview and Statistics are peer panels, with one active at a time. Which component expresses that relationship?

- A. Accordion with every panel always open
- B. Tabs
- C. Toast
- D. Separator

**Answer:** B. Tabs

**Why:** Tabs associate each tab control with its corresponding panel.

### 163. Choose one answer.

Which component provides a visual container for a self-contained match summary?

- A. Toggle
- B. Command
- C. Card
- D. Select

**Answer:** C. Card

**Why:** A card groups related summary content in one surface.

### 164. Choose one answer.

A standings view has team, wins, and points columns with meaningful headers. Which component fits the data?

- A. Badge
- B. Tooltip
- C. Table
- D. Card alone

**Answer:** C. Table

**Why:** Rows and column headers preserve the relationships between values.

### 165. Choose one answer.

Which pair shows known upload completion and an unknown loading layout, respectively?

- A. Sheet and Separator
- B. Badge and Avatar
- C. Progress and Skeleton
- D. Skeleton and Progress

**Answer:** C. Progress and Skeleton

**Why:** Progress can show a known completion value. Skeletons reserve a visual shape while content loads.

### 166. Choose one answer.

Which pair best represents a compact “Final” status and a player portrait?

- A. Card and Separator
- B. Tabs and Toggle
- C. Badge and Avatar
- D. Avatar and Badge

**Answer:** C. Badge and Avatar

**Why:** A badge labels status while an avatar represents an entity or person.

### 167. Choose one answer.

You want a searchable palette for actions such as “Open match” and “Invite player.” Which component fits?

- A. Command
- B. Separator
- C. Avatar
- D. Progress

**Answer:** A. Command

**Why:** A command palette lets a user search and select commands or options.

### 168. Choose one answer.

Which component models a toolbar button with a persistent pressed or unpressed state?

- A. Sheet
- B. Toggle
- C. Tooltip
- D. Card

**Answer:** B. Toggle

**Why:** A toggle exposes a binary pressed state.

### 169. Choose one answer.

What is the purpose of a Separator between two groups of actions?

- A. Announce a successful mutation
- B. Indicate a division between the groups
- C. Trap keyboard focus
- D. Select one of the groups

**Answer:** B. Indicate a division between the groups

**Why:** Separators mark a visual or semantic boundary.

### 170. Choose one answer.

A dialog heading has id="edit-title". Which attribute connects that heading to the dialog’s accessible name?

- A. aria-controls="edit-title"
- B. aria-expanded="edit-title"
- C. aria-describedby="edit-title" alone
- D. aria-labelledby="edit-title"

**Answer:** D. aria-labelledby="edit-title"

**Why:** aria-labelledby references the element supplying the name. A description serves a different purpose.

### 171. Choose one answer.

While a modal dialog is open, what should generally happen to keyboard focus?

- A. Move inside and cycle among the dialog’s focusable controls
- B. Stay on the obscured page indefinitely
- C. Disappear until the mouse moves
- D. Move to the browser address bar on every Tab

**Answer:** A. Move inside and cycle among the dialog’s focusable controls

**Why:** Modal keyboard interaction keeps focus in the active dialog.

### 172. Choose one answer.

After a keyboard user dismisses a dialog with Escape and its opener still exists, where should focus normally return?

- A. To an unrelated page footer
- B. Always to the URL bar
- C. To the first hidden modal control
- D. To the button that opened it

**Answer:** D. To the button that opened it

**Why:** Returning focus to the invoker lets the user continue the original workflow.

### 173. Choose one answer.

A custom icon trigger should open a menu by keyboard as well as by mouse. Which implementation gives a sound baseline?

- A. A div with only an onClick listener
- B. A named native button with visible keyboard focus
- C. A span hidden from assistive technology
- D. An unlabeled image with a hover handler

**Answer:** B. A named native button with visible keyboard focus

**Why:** A native button supplies keyboard activation semantics. A meaningful name identifies the action.

### 174. Choose one answer.

In a Radix-based shadcn component, what does asChild let a trigger do?

- A. Change the React parent through a portal
- B. Force the child into another browser tab
- C. Remove all event handlers from the child
- D. Compose trigger behavior onto its child element

**Answer:** D. Compose trigger behavior onto its child element

**Why:** A suitable child forwards the attributes, handlers and ref expected by the primitive.

### 175. Choose one answer.

A Dialog uses a portal, and its Button uses a cn helper plus named variants. Which statement is accurate?

- A. cn controls keyboard focus and the portal resolves class conflicts
- B. The portal can change DOM placement, and cn can combine conditional classes
- C. Variants require a new portal per size
- D. The portal starts a separate React application and cn fetches styles

**Answer:** B. The portal can change DOM placement, and cn can combine conditional classes

**Why:** Portals preserve React ownership. Class helpers and variant definitions manage styling choices.

## Git, GitHub, and Husky

### 176. Choose one answer.

On a flight with no network, which operation can still record work in an existing local repository?

- A. Fetching newly published remote commits
- B. Pushing to a remote on GitHub
- C. Opening a pull request on github.com
- D. git commit

**Answer:** D. git commit

**Why:** Git stores commits in the local repository. Network access is needed to exchange them with a remote host.

### 177. Choose one answer.

Which commands start a new repository in an existing folder and inspect its commit history, respectively?

- A. git fetch and git diff
- B. git tag and git status
- C. git init and git log
- D. git clone and git add

**Answer:** C. git init and git log

**Why:** git init creates repository metadata. Once commits exist, git log displays their history.

### 178. Choose one answer.

You need a local copy of a teammate’s remote repository and its history. Which command fits?

- A. git tag
- B. git clone
- C. git status
- D. git init alone

**Answer:** B. git clone

**Why:** Cloning obtains repository objects and sets up a local checkout and remote.

### 179. Choose one answer.

You edit a tracked file, stage it, then edit it again. What does plain git diff normally show?

- A. Only untracked files
- B. Only the staged version relative to HEAD
- C. The newer unstaged edit relative to the index
- D. All commits made by your team

**Answer:** C. The newer unstaged edit relative to the index

**Why:** Plain git diff compares the working tree with the staging area.

### 180. Choose one answer.

Which command summarizes staged, unstaged, and untracked changes before you commit?

- A. git fetch
- B. git tag
- C. git status
- D. git log

**Answer:** C. git status

**Why:** Status shows the state of the index and working tree.

### 181. Choose one answer.

You stage lineup.js, edit it again, and run git commit without -a or path arguments. Which version is committed?

- A. Both versions as two commits
- B. The version currently on the remote
- C. The version from the last git add
- D. The latest unstaged version automatically

**Answer:** C. The version from the last git add

**Why:** A normal commit records the contents of the index.

### 182. Choose one answer.

Which command creates branch feature and switches to it?

- A. git switch feature when it does not exist
- B. git merge feature
- C. git tag feature
- D. git switch -c feature

**Answer:** D. git switch -c feature

**Why:** The -c option creates the branch at the selected starting point.

### 183. Choose one answer.

You are on main and want to integrate the feature branch into it locally. Which command fits?

- A. git merge feature
- B. git push feature
- C. git switch feature
- D. git clone feature

**Answer:** A. git merge feature

**Why:** Merge integrates the named branch into the current branch.

### 184. Choose one answer.

You want updated origin/main information before deciding whether to integrate it. Which command fits?

- A. git revert HEAD
- B. git merge origin/main
- C. git pull origin main
- D. git fetch origin

**Answer:** D. git fetch origin

**Why:** Fetch updates remote-tracking information without integrating it into your current branch.

### 185. Choose one answer.

How does git pull normally differ from git fetch alone?

- A. Fetch always rebases the current branch
- B. Pull fetches and then integrates according to configuration or flags
- C. Pull creates a GitHub release
- D. Pull only uploads local commits

**Answer:** B. Pull fetches and then integrates according to configuration or flags

**Why:** Pull can integrate by merge or rebase, or fast-forward when applicable.

### 186. Choose one answer.

You committed a change locally. Which command normally sends the commit to your configured remote branch?

- A. git push
- B. git log
- C. git stash push
- D. git add

**Answer:** A. git push

**Why:** Push transfers local commits and requests a remote reference update.

### 187. Choose one answer.

A tracked config file still appears as modified after its path is added to .gitignore. Why?

- A. Ignore rules primarily affect untracked paths
- B. The ignore file must be kept outside the repository
- C. A push is required before ignore rules apply
- D. Ignore rules apply only to branches

**Answer:** A. Ignore rules primarily affect untracked paths

**Why:** A file already in the index remains tracked.

### 188. Choose one answer.

You have tracked edits and a new untracked notes.txt. What does ordinary git stash push normally leave in the working tree?

- A. A signed release tag
- B. The untracked notes.txt
- C. A new remote branch
- D. All tracked edits only

**Answer:** B. The untracked notes.txt

**Why:** Default stashing saves tracked changes. Including untracked files requires an option such as -u.

### 189. Choose one answer.

A bad commit is already shared. Which command creates a new commit undoing its changes?

- A. git fetch <commit>
- B. git tag <commit>
- C. git revert <commit>
- D. git reset --hard <commit>

**Answer:** C. git revert <commit>

**Why:** Revert records an inverse change and preserves the existing commit history.

### 190. Choose one answer.

What is the main risk of git reset --hard HEAD when tracked files have uncommitted edits?

- A. It can discard those edits
- B. It automatically closes all pull requests
- C. It publishes the changes immediately
- D. It deletes every remote branch

**Answer:** A. It can discard those edits

**Why:** A hard reset aligns the index and tracked working-tree files with the target commit.

### 191. Choose one answer.

Two branches changed the same lines incompatibly. What should you do before completing the merge?

- A. Push before examining the file
- B. Delete both branches
- C. Commit the conflict markers as the required final form
- D. Resolve the intended combined content and stage the resolved file

**Answer:** D. Resolve the intended combined content and stage the resolved file

**Why:** Git needs a resolved version in the index to finish the merge.

### 192. Choose one answer.

Which pairing correctly distinguishes a Git tag from a GitHub release?

- A. A tag is an issue, and a release is a pull request
- B. A tag stages a file, and a release creates a branch
- C. A tag marks a revision, and a release can add notes and downloadable assets
- D. A tag always makes the repository public

**Answer:** C. A tag marks a revision, and a release can add notes and downloadable assets

**Why:** Releases are a hosting feature commonly associated with a version tag.

### 193. Choose one answer.

A teammate opens a draft pull request. What must happen before GitHub can merge it?

- A. It must be cloned into a new fork
- B. It must be marked ready for review and meet applicable merge requirements
- C. It must become an issue
- D. It must delete the source branch first

**Answer:** B. It must be marked ready for review and meet applicable merge requirements

**Why:** A draft communicates work in progress. Opening it does not merge the changes.

### 194. Choose one answer.

What does forking a GitHub repository normally give you?

- A. Ownership of every upstream branch
- B. Approval of an upstream pull request
- C. Write access to the upstream repository
- D. A separate associated repository under an account or organization

**Answer:** D. A separate associated repository under an account or organization

**Why:** A fork can host a proposed change. An issue tracks a bug or task, while a pull request proposes merging code.

### 195. Choose one answer.

Where should a project put a YAML workflow that runs tests on pull requests?

- A. .github/issues/
- B. .husky/workflows/
- C. .github/workflows/
- D. public/actions/

**Answer:** C. .github/workflows/

**Why:** GitHub Actions discovers workflow definition files in .github/workflows.

### 196. Choose one answer.

How can the team require passing CI checks and approvals before merging into main?

- A. Write the requirement only in a commit message
- B. Configure branch protection or applicable repository rules
- C. Name the branch protected-main
- D. Install a local editor extension

**Answer:** B. Configure branch protection or applicable repository rules

**Why:** Repository-level rules can enforce checks and review requirements for targeted branches.

### 197. Choose one answer.

Which setup matches the guide’s npm workflow for adding Husky to a project?

- A. Install a GitHub release and rename it pre-commit
- B. Place lint commands in README only
- C. Install husky as a dev dependency and run npx husky init
- D. Add a .gitignore rule for commits

**Answer:** C. Install husky as a dev dependency and run npx husky init

**Why:** Initialization configures hook support and commonly sets a prepare script. Shared hooks live under .husky/.

### 198. Choose one answer.

You want lint checks on staged files and a separate check of the proposed commit message. Which pairing fits?

- A. pre-commit with lint-staged, then commit-msg for the message
- B. commit-msg for staged linting, then post-checkout for the message
- C. post-commit for both checks to prevent the commit
- D. pre-push for the message, then post-merge for staged files

**Answer:** A. pre-commit with lint-staged, then commit-msg for the message

**Why:** pre-commit can stop a commit when a check fails. commit-msg receives the proposed message file.

### 199. Choose one answer.

Which hook can reject a push before the remote refs are updated?

- A. post-merge
- B. post-checkout
- C. post-commit
- D. pre-push

**Answer:** D. pre-push

**Why:** A failing pre-push hook can abort the local push operation.

### 200. Choose one answer.

A teammate says post-commit can veto a commit and local Husky checks make CI unnecessary. Which response is accurate?

- A. post-commit runs after the commit exists, and local hooks can be skipped
- B. Local hooks execute on GitHub for every contributor automatically
- C. post-commit always deletes a failed commit automatically
- D. Husky itself supplies every linter and test

**Answer:** A. post-commit runs after the commit exists, and local hooks can be skipped

**Why:** Use a pre-commit or commit-msg check to block a local commit. CI independently checks pushed work.

