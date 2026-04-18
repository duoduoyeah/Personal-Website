---
layout: post
title: "Interactive Figures with Chart.js"
date: 2026-04-18
---

A short demo of how I embed interactive figures in posts on this site.
The chart below is fully interactive: hover it to see a vertical guide,
a traveling dot on each line, and a tooltip with the values at that x.

<style>
  /* Self-contained styles for the figure. Copy this block into any post. */
  .fig-card {
    background: #1a1a1a;
    border: 1px solid #2e2e2e;
    border-radius: 14px;
    padding: 24px 28px 18px;
    margin: 32px 0;
    color: #e6e6e6;
    box-shadow: 0 1px 2px rgba(0,0,0,0.35);
  }
  .fig-head {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 16px;
    margin-bottom: 4px;
  }
  .fig-title {
    margin: 0;
    font-size: 1.05rem;
    font-weight: 600;
    color: #f2f2f2;
    letter-spacing: 0.01em;
  }
  .fig-sub {
    margin: 4px 0 0;
    font-size: 0.82rem;
    color: #7aa2ff;
    opacity: 0.9;
  }
  .fig-export {
    background: transparent;
    color: #d0d0d0;
    border: 1px solid #3a3a3a;
    border-radius: 6px;
    padding: 4px 10px;
    font-size: 0.75rem;
    cursor: pointer;
    transition: background 0.15s, border-color 0.15s;
  }
  .fig-export:hover { background: #2a2a2a; border-color: #555; }
  .fig-canvas-wrap {
    position: relative;
    height: 340px;
    margin-top: 8px;
  }
  .fig-caption {
    margin: 6px 0 0;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 0.78rem;
    color: #8a8a8a;
  }
</style>

<div class="fig-card">
  <div class="fig-head">
    <div>
      <h3 class="fig-title">Failure Modes of Approximation</h3>
      <p class="fig-sub">Top-K fails on flat distributions; Sampling fails on spiky ones; vAttention bridges the gap.</p>
    </div>
    <button class="fig-export" onclick="exportFig('demo-chart','failure-modes.png')">Export PNG</button>
  </div>
  <div class="fig-canvas-wrap">
    <canvas id="demo-chart"></canvas>
  </div>
  <p class="fig-caption">Figure 1: Error vs. Distribution Flatness. vAttention maintains low error even where Top-K fails.</p>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.7/dist/chart.umd.min.js"></script>
<script>
(function () {
  const labels = ['Spiky (Peaked)', '', '', '', '', '', '', '', '', '', 'Flat (Uniform)'];
  const topK     = [ 5,  6,  9, 15, 28, 50, 70, 82, 88, 92, 95];
  const sampling = [82, 75, 66, 54, 42, 30, 20, 13,  9,  7,  6];
  const hybrid   = [ 4,  5,  7, 10, 14, 18, 22, 26, 30, 33, 35];

  const COL = {
    topK:     '#bdbdbd',
    sampling: '#ff8a3d',
    hybrid:   '#ffd23f',
    grid:     'rgba(255,255,255,0.06)',
    axis:     'rgba(255,255,255,0.35)',
    text:     '#c9c9c9',
  };

  // Plugin: vertical guide line at the hovered x.
  const verticalLine = {
    id: 'verticalLine',
    afterDraw(chart) {
      const active = chart.tooltip && chart.tooltip.getActiveElements
        ? chart.tooltip.getActiveElements()
        : [];
      if (!active.length) return;
      const x = active[0].element.x;
      const { top, bottom } = chart.chartArea;
      const ctx = chart.ctx;
      ctx.save();
      ctx.beginPath();
      ctx.moveTo(x, top);
      ctx.lineTo(x, bottom);
      ctx.lineWidth = 1;
      ctx.strokeStyle = 'rgba(255,255,255,0.28)';
      ctx.stroke();
      ctx.restore();
    }
  };

  const ctx = document.getElementById('demo-chart').getContext('2d');
  new Chart(ctx, {
    type: 'line',
    data: {
      labels,
      datasets: [
        {
          label: 'Top-K Only',
          data: topK,
          borderColor: COL.topK,
          backgroundColor: COL.topK,
          borderDash: [6, 6],
          borderWidth: 2,
          tension: 0.4,
          pointRadius: 0,
          pointHoverRadius: 7,
          pointHoverBorderWidth: 2,
          pointHoverBorderColor: '#fff',
          pointHoverBackgroundColor: COL.topK,
        },
        {
          label: 'Sampling Only',
          data: sampling,
          borderColor: COL.sampling,
          backgroundColor: COL.sampling,
          borderDash: [6, 6],
          borderWidth: 2,
          tension: 0.4,
          pointRadius: 0,
          pointHoverRadius: 7,
          pointHoverBorderWidth: 2,
          pointHoverBorderColor: '#fff',
          pointHoverBackgroundColor: COL.sampling,
        },
        {
          label: 'vAttention (Hybrid)',
          data: hybrid,
          borderColor: COL.hybrid,
          backgroundColor: COL.hybrid,
          borderWidth: 3,
          tension: 0.4,
          pointRadius: 0,
          pointHoverRadius: 8,
          pointHoverBorderWidth: 2,
          pointHoverBorderColor: '#fff',
          pointHoverBackgroundColor: COL.hybrid,
        },
      ],
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false, axis: 'x' },
      plugins: {
        legend: {
          position: 'top',
          labels: { color: COL.text, usePointStyle: true, boxWidth: 8, boxHeight: 8, padding: 18 },
        },
        tooltip: {
          backgroundColor: 'rgba(20,20,20,0.95)',
          borderColor: '#3a3a3a',
          borderWidth: 1,
          titleColor: '#fff',
          bodyColor: '#e6e6e6',
          padding: 12,
          cornerRadius: 6,
          displayColors: false,
          callbacks: {
            title: () => '',
            label: (item) => `${item.dataset.label} : ${item.formattedValue}`,
            labelTextColor: (item) => item.dataset.borderColor,
          },
        },
      },
      scales: {
        x: {
          grid: { display: false },
          border: { color: COL.axis },
          ticks: { color: COL.text, maxRotation: 0, font: { size: 11 } },
          title: {
            display: true,
            text: 'Attention Distribution Flatness (Entropy) →',
            color: COL.text,
            font: { size: 12 },
            padding: { top: 10 },
          },
        },
        y: {
          grid: { color: COL.grid },
          border: { color: COL.axis },
          ticks: { display: false },
          title: {
            display: true,
            text: 'Approximation Error',
            color: COL.text,
            font: { size: 12 },
          },
        },
      },
    },
    plugins: [verticalLine],
  });
})();

function exportFig(canvasId, filename) {
  const canvas = document.getElementById(canvasId);
  const link = document.createElement('a');
  link.download = filename;
  link.href = canvas.toDataURL('image/png');
  link.click();
}
</script>

## How it works

Three ingredients, all of them boring on purpose:

1. **Chart.js from a CDN.** One `<script>` tag — no bundler, no npm. Works
   on GitHub Pages out of the box.
2. **A `<canvas>` inside a styled card.** The card's colors, rounded
   corners, and monospaced caption do most of the "this looks like a paper
   figure" work. The chart itself just renders clean lines.
3. **Two interaction tricks** to match the reference aesthetic:
   - `interaction.mode = 'index'` — hover anywhere in a column and every
     series lights up at that x.
   - A tiny custom plugin (`verticalLine` above) draws the gray hover
     guide by reading `chart.tooltip.getActiveElements()` in `afterDraw`.
     Chart.js handles the traveling dot itself via `pointHoverRadius`.

## Template to copy

For a new figure in a new post: copy the `<style>` block, the `<div
class="fig-card">` markup, and the `<script>` that builds the chart.
Swap the `labels` / `datasets` arrays, retitle the card, done. If you want
multiple figures on one page, load Chart.js once and give each canvas its
own id.

## When not to use this

If the figure is a static conceptual diagram (boxes and arrows, a
commutative diagram, architecture sketch), use SVG or a rendered PNG —
interactivity adds nothing. Use Chart.js when the reader genuinely
benefits from scrubbing across an x-axis to compare series.
