<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Smart Battery Charging Monitor</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --green: #22c55e;
      --yellow: #eab308;
      --red: #ef4444;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: var(--bg);
      color: var(--text);
      padding: 1rem;
    }

    .card {
      background: var(--card);
      width: 100%;
      max-width: 420px;
      padding: 2rem;
      border-radius: 1rem;
      box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.4);
      text-align: center;
    }

    h1 { margin: 0 0 0.5rem; font-size: 1.5rem; }
    p.subtitle { margin: 0 0 1.5rem; color: var(--muted); font-size: 0.9rem; }

    .battery-shell {
      width: 180px;
      height: 84px;
      border: 4px solid #cbd5e1;
      border-radius: 12px;
      margin: 0 auto 1.25rem;
      padding: 4px;
      position: relative;
      display: flex;
      align-items: center;
    }

    .battery-shell::after {
      content: "";
      position: absolute;
      right: -12px;
      width: 8px;
      height: 28px;
      background: #cbd5e1;
      border-radius: 0 4px 4px 0;
    }

    .battery-fill {
      height: 100%;
      width: 50%;
      background: var(--green);
      border-radius: 6px;
      transition: width 0.3s ease, background-color 0.3s ease;
    }

    .percentage { font-size: 2.25rem; font-weight: 700; margin-bottom: 0.25rem; }
    .status { color: var(--muted); margin-bottom: 1.25rem; font-size: 0.95rem; }

    .alert-box {
      padding: 0.85rem;
      border-radius: 0.5rem;
      font-weight: 600;
      font-size: 0.9rem;
      background: rgba(34, 197, 94, 0.15);
      color: var(--green);
      margin-bottom: 1.5rem;
    }

    .controls {
      border-top: 1px solid #334155;
      padding-top: 1.25rem;
      text-align: left;
      font-size: 0.85rem;
      color: var(--muted);
    }

    input[type="range"] { width: 100%; margin: 0.5rem 0; cursor: pointer; }
    label { display: flex; align-items: center; gap: 0.5rem; cursor: pointer; margin-top: 0.5rem; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Smart Battery Monitor</h1>
    <p class="subtitle">Optimal charge range: 20% – 80%</p>

    <div class="battery-shell">
      <div class="battery-fill" id="batteryFill"></div>
    </div>

    <div class="percentage" id="levelText">--%</div>
    <div class="status" id="statusText">Detecting battery...</div>
    <div class="alert-box" id="alertBox">Checking battery health...</div>

    <div class="controls">
      <div><strong>Test Simulator</strong> (if browser API is unavailable)</div>
      <input type="range" id="simSlider" min="1" max="100" value="75" />
      <label>
        <input type="checkbox" id="simCharging" checked />
        Simulate Charger Plugged In
      </label>
    </div>
  </div>

  <script>
    const fill = document.getElementById("batteryFill");
    const levelText = document.getElementById("levelText");
    const statusText = document.getElementById("statusText");
    const alertBox = document.getElementById("alertBox");
    const simSlider = document.getElementById("simSlider");
    const simCharging = document.getElementById("simCharging");

    function updateUI(level, isCharging) {
      fill.style.width = `${level}%`;
      levelText.textContent = `${level}%`;
      statusText.textContent = isCharging ? "⚡ Charging" : "🔋 Discharging";

      if (level >= 80 && isCharging) {
        fill.style.background = "var(--yellow)";
        alertBox.style.background = "rgba(234, 179, 8, 0.15)";
        alertBox.style.color = "var(--yellow)";
        alertBox.textContent = "⚠️ Unplug charger! Reached 80% optimal limit.";
      } else if (level <= 20 && !isCharging) {
        fill.style.background = "var(--red)";
        alertBox.style.background = "rgba(239, 68, 68, 0.15)";
        alertBox.style.color = "var(--red)";
        alertBox.textContent = "🔌 Low battery! Plug in charger soon.";
      } else {
        fill.style.background = "var(--green)";
        alertBox.style.background = "rgba(34, 197, 94, 0.15)";
        alertBox.style.color = "var(--green)";
        alertBox.textContent = "✅ Battery level is in the healthy zone.";
      }
    }

    // Use real device battery if supported
    if ("getBattery" in navigator) {
      navigator.getBattery().then((battery) => {
        const syncBattery = () => {
          const pct = Math.round(battery.level * 100);
          simSlider.value = pct;
          simCharging.checked = battery.charging;
          updateUI(pct, battery.charging);
        };
        syncBattery();
        battery.addEventListener("levelchange", syncBattery);
        battery.addEventListener("chargingchange", syncBattery);
      });
    } else {
      updateUI(Number(simSlider.value), simCharging.checked);
    }

    // Manual simulator controls
    simSlider.addEventListener("input", () => {
      updateUI(Number(simSlider.value), simCharging.checked);
    });
    simCharging.addEventListener("change", () => {
      updateUI(Number(simSlider.value), simCharging.checked);
    });
  </script>
</body>
</html>
