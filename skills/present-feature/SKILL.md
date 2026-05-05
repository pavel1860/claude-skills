---
name: present-feature
description: >
  Creates an interactive walkthrough overlay in the browser to present and explain a feature.
  Highlights UI elements one at a time with floating tooltip explanations, step indicators,
  and Next/Back navigation. Runs entirely via Chrome DevTools JavaScript injection — no source
  code changes. Use when the user asks to present, demo, showcase, or walk through a feature,
  even if they don't explicitly say "walkthrough".
allowedTools:
  - mcp__chrome-devtools__take_screenshot
  - mcp__chrome-devtools__take_snapshot
  - mcp__chrome-devtools__navigate_page
  - mcp__chrome-devtools__list_pages
  - mcp__chrome-devtools__select_page
  - mcp__chrome-devtools__click
  - mcp__chrome-devtools__evaluate_script
  - mcp__chrome-devtools__list_console_messages
---

# Present Feature — Interactive Walkthrough

Create an interactive, step-by-step walkthrough overlay in the browser to present a feature. This skill runs **entirely in the browser via JavaScript injection** — it must NEVER modify source code files.

## Step 1: Understand the Feature

Read the user's request to determine:
- **Which feature** to present (e.g., "Settings", "Billing Dashboard")
- **Which page** it lives on (e.g., `/dashboard`, `/settings`)

If unclear, ask the user.

## Step 2: Explore the UI

1. Navigate to the correct page using `navigate_page`
2. Take a **snapshot** (`take_snapshot`) to get the a11y tree with UIDs
3. Take a **screenshot** to see the visual layout
4. Identify the key UI elements to highlight — find their selectors by examining:
   - `data-testid` attributes (preferred)
   - Unique text content (column headers, labels, values)
   - Structural selectors (closest `.rounded-xl`, parent `tr`, etc.)

## Step 3: Design the Walkthrough Steps

Plan 4-8 steps that tell a story. Each step needs:

| Field | Description |
|-------|-------------|
| `title` | Short heading (2-5 words) |
| `text` | Explanation (1-3 sentences). Answer: what is this? why does it matter? |
| `selector` | CSS selector to find the element |
| `match` | (optional) Text content to match when selector returns multiple elements |
| `getEl` | How to derive the highlight target from the matched element |
| `position` | Tooltip placement: `left`, `right`, `bottom`, or `top` |

**Step flow should follow this pattern:**
1. Start with the **big picture** — highlight the whole component/section
2. Zoom into **key elements** — column headers, specific values, controls
3. Show **comparisons** — primary vs secondary items, active vs inactive states
4. End with **how it works** — formula, calculation, or interaction tip

## Step 4: Inject the Walkthrough

Use `evaluate_script` to inject a self-contained walkthrough. The script must:

1. **Clean up** any previous walkthrough (`#feature-walkthrough`)
2. **Create a container** div with id `feature-walkthrough`
3. **Inject styles** for overlay, highlight, tooltip, buttons, dots
4. **Define steps** array with selectors and content
5. **Render function** that:
   - Finds the target element for the current step
   - Scrolls it into view
   - Creates a highlight box (orange border + dimmed background)
   - Creates a floating tooltip with title, text, step indicator, dots, and nav buttons
   - Positions the tooltip based on `position` (with fallback if off-screen)
6. **Navigation**: Next, Back, Skip, Done buttons
7. **Cleanup function** that removes the container on Done/Skip

### Walkthrough Script Template

```javascript
() => {
  // Clean up previous
  const existing = document.getElementById('feature-walkthrough');
  if (existing) existing.remove();

  const steps = [
    {
      // Use data-testid when available, fall back to text matching
      selector: '[data-testid="section-name"]',
      getEl: (el) => el.closest('.rounded-xl'),
      title: 'Section Title',
      text: 'Explanation of what this section does and why it matters.',
      position: 'left', // left | right | bottom | top
    },
    {
      selector: 'th',
      match: 'Column Name',    // match by exact text content
      getEl: (el) => el,
      title: 'Column Title',
      text: 'What this column measures and how to read it.',
      position: 'bottom',
    },
    {
      selector: 'td',
      match: '78.9%',           // match a specific value
      getEl: (el) => el.parentElement,  // highlight the whole row
      title: 'Specific Value',
      text: 'What this value means in context.',
      position: 'left',
    },
  ];

  const container = document.createElement('div');
  container.id = 'feature-walkthrough';
  document.body.appendChild(container);

  const style = document.createElement('style');
  style.textContent = `
    #feature-walkthrough .wt-highlight {
      position: absolute; z-index: 9999;
      border: 3px solid #f97316;
      border-radius: 8px;
      box-shadow: 0 0 0 4000px rgba(0,0,0,0.35), 0 0 20px rgba(249,115,22,0.5);
      pointer-events: none;
      transition: all 0.3s ease;
    }
    #feature-walkthrough .wt-tooltip {
      position: absolute; z-index: 10000;
      background: white; border-radius: 12px;
      padding: 20px 24px; max-width: 340px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.2);
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      transition: all 0.3s ease;
    }
    #feature-walkthrough .wt-step {
      font-size: 11px; font-weight: 600; color: #f97316;
      text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px;
    }
    #feature-walkthrough .wt-title {
      font-size: 16px; font-weight: 700; color: #1a1a1a; margin-bottom: 8px;
    }
    #feature-walkthrough .wt-text {
      font-size: 13px; line-height: 1.5; color: #555; margin-bottom: 16px;
    }
    #feature-walkthrough .wt-actions {
      display: flex; justify-content: space-between; align-items: center;
    }
    #feature-walkthrough .wt-dots {
      display: flex; gap: 6px;
    }
    #feature-walkthrough .wt-dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: #ddd; transition: background 0.2s;
    }
    #feature-walkthrough .wt-dot.active { background: #f97316; }
    #feature-walkthrough .wt-btns { display: flex; gap: 8px; }
    #feature-walkthrough .wt-btn {
      padding: 6px 14px; border-radius: 6px; font-size: 13px;
      font-weight: 500; cursor: pointer; border: none; transition: all 0.15s;
    }
    #feature-walkthrough .wt-btn-secondary {
      background: #f3f4f6; color: #555;
    }
    #feature-walkthrough .wt-btn-secondary:hover { background: #e5e7eb; }
    #feature-walkthrough .wt-btn-primary {
      background: #f97316; color: white;
    }
    #feature-walkthrough .wt-btn-primary:hover { background: #ea580c; }
  `;
  container.appendChild(style);

  let currentStep = 0;

  function findElement(step) {
    if (step.match) {
      for (const el of document.querySelectorAll(step.selector)) {
        if (el.textContent.trim() === step.match) return step.getEl(el);
      }
    } else if (step.matchNth) {
      let count = 0;
      for (const el of document.querySelectorAll(step.selector)) {
        if (el.textContent.trim() === step.matchNth.text) {
          if (count === step.matchNth.index) return step.getEl(el);
          count++;
        }
      }
    } else {
      const el = document.querySelector(step.selector);
      return el ? step.getEl(el) : null;
    }
    return null;
  }

  function render() {
    container.querySelectorAll('.wt-highlight, .wt-tooltip').forEach(e => e.remove());
    const step = steps[currentStep];
    const el = findElement(step);
    if (!el) return;

    el.scrollIntoView({ behavior: 'smooth', block: 'center' });

    setTimeout(() => {
      const rect = el.getBoundingClientRect();

      // Highlight
      const hl = document.createElement('div');
      hl.className = 'wt-highlight';
      hl.style.top = (rect.top - 4 + window.scrollY) + 'px';
      hl.style.left = (rect.left - 4) + 'px';
      hl.style.width = (rect.width + 8) + 'px';
      hl.style.height = (rect.height + 8) + 'px';
      container.appendChild(hl);

      // Tooltip
      const tt = document.createElement('div');
      tt.className = 'wt-tooltip';
      tt.innerHTML = `
        <div class="wt-step">Step ${currentStep + 1} of ${steps.length}</div>
        <div class="wt-title">${step.title}</div>
        <div class="wt-text">${step.text}</div>
        <div class="wt-actions">
          <div class="wt-dots">
            ${steps.map((_, i) => `<div class="wt-dot ${i === currentStep ? 'active' : ''}"></div>`).join('')}
          </div>
          <div class="wt-btns">
            ${currentStep > 0
              ? '<button class="wt-btn wt-btn-secondary" id="wt-prev">Back</button>'
              : '<button class="wt-btn wt-btn-secondary" id="wt-close">Skip</button>'}
            ${currentStep < steps.length - 1
              ? '<button class="wt-btn wt-btn-primary" id="wt-next">Next</button>'
              : '<button class="wt-btn wt-btn-primary" id="wt-done">Done</button>'}
          </div>
        </div>
      `;
      container.appendChild(tt);

      // Position tooltip relative to highlighted element
      const ttRect = tt.getBoundingClientRect();
      let top, left;
      if (step.position === 'left') {
        top = rect.top + window.scrollY + (rect.height / 2) - (ttRect.height / 2);
        left = rect.left - ttRect.width - 20;
        if (left < 10) { top = rect.bottom + window.scrollY + 16; left = rect.left; }
      } else if (step.position === 'right') {
        top = rect.top + window.scrollY + (rect.height / 2) - (ttRect.height / 2);
        left = rect.right + 20;
        if (left + ttRect.width > window.innerWidth - 10) { top = rect.bottom + window.scrollY + 16; left = rect.left; }
      } else if (step.position === 'top') {
        top = rect.top + window.scrollY - ttRect.height - 16;
        left = rect.left + (rect.width / 2) - (ttRect.width / 2);
        if (top < 10) { top = rect.bottom + window.scrollY + 16; }
      } else {
        top = rect.bottom + window.scrollY + 16;
        left = rect.left + (rect.width / 2) - (ttRect.width / 2);
      }
      left = Math.max(10, Math.min(left, window.innerWidth - ttRect.width - 10));
      tt.style.top = top + 'px';
      tt.style.left = left + 'px';

      // Button handlers
      const next = document.getElementById('wt-next');
      const prev = document.getElementById('wt-prev');
      const done = document.getElementById('wt-done');
      const close = document.getElementById('wt-close');
      if (next) next.onclick = () => { currentStep++; render(); };
      if (prev) prev.onclick = () => { currentStep--; render(); };
      if (done) done.onclick = cleanup;
      if (close) close.onclick = cleanup;
    }, 300);
  }

  function cleanup() { container.remove(); }

  render();
  return `Walkthrough started — ${steps.length} steps`;
}
```

## Step 5: Verify and Screenshot

After injecting:
1. Take a **screenshot** to confirm Step 1 renders correctly
2. Present the screenshot to the user
3. Tell the user how to navigate: **Next** to advance, **Back** to go back, **Skip/Done** to dismiss

## Rules

1. **NEVER modify source code** — everything runs via `evaluate_script` in the browser
2. **Always take a snapshot first** to find reliable selectors (data-testid > text match > structural)
3. **Keep tooltips concise** — max 2-3 sentences per step. Users can click through quickly.
4. **Use a consistent accent color** (the example uses `#f97316` orange) so the walkthrough feels visually distinct from the underlying app
5. **Handle missing elements gracefully** — if a selector doesn't match, skip to the next step
6. **Clean up previous walkthroughs** — always remove `#feature-walkthrough` before creating a new one
7. **Test with screenshot** — always verify at least the first step renders before telling the user it's ready
8. **Adapt steps to the feature** — don't reuse the same steps. Read the page, understand the feature, and create steps that tell its specific story.
