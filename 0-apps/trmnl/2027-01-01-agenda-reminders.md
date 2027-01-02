<div id="reminder" style="padding:14px 28px;font-family:Consolas,'Courier New',monospace;color:#000;background:#fff;box-sizing:border-box;height:100vh;overflow:hidden"></div>
<script>
// Fills the screen with agenda reminders, starting at the slot for the current Pacific time
// and carrying on into the following slots until there is no room for another line.
// The date, the time and the San Francisco temperature sit in the bottom right corner.
// "content" is the reminders file from GitHub, base64 encoded.
const state = { b64: "{{ content | strip_newlines }}", zone: "America/Los_Angeles" };

const FONT = "font-family:Consolas,'Courier New',monospace";
const HEADING = "font-size:30px;font-weight:bold";
const HEADING_RULED = HEADING + ";border-top:3px solid #000;margin-top:6px;padding-top:4px";
const BODY = "font-size:26px";
// Open-Meteo: free, no key. The coordinates are San Francisco.
const WEATHER_URL = "https://api.open-meteo.com/v1/forecast?latitude=37.80&longitude=-122.44&current=temperature_2m&temperature_unit=fahrenheit";

const decode = (b64) => new TextDecoder().decode(Uint8Array.from(atob(b64), (c) => c.charCodeAt(0)));

// Turns minutes since midnight into a clock time like "8:00pm" or "12:20pm".
const clock = (minutes) => {
  const hour = Math.floor(minutes / 60);
  const minute = String(minutes % 60).padStart(2, "0");
  return (hour % 12 || 12) + ":" + minute + (hour < 12 ? "am" : "pm");
};

// A section starts at a heading like "## 09:15 Breakfast" (24-hour time in the file).
const parseSections = (text) => {
  const sections = [];
  text.split(/\r?\n/).forEach((line) => {
    const m = line.match(/^#{2,3} (\d\d):(\d\d) (.+)$/);
    if (m) sections.push({ minutes: Number(m[1]) * 60 + Number(m[2]), title: m[3], lines: [] });
    else if (sections.length && line.trim()) sections[sections.length - 1].lines.push(line.replace(/^\*\s*/, "• ").replace(/^#+\s*/, ""));
  });
  return sections.sort((a, b) => a.minutes - b.minutes);
};

const nowMinutes = () => {
  const parts = new Intl.DateTimeFormat("en-US", { timeZone: state.zone, hourCycle: "h23", hour: "2-digit", minute: "2-digit" }).formatToParts(new Date());
  const get = (type) => Number(parts.find((p) => p.type === type).value);
  return get("hour") * 60 + get("minute");
};

// Adds one line. Returns false, and takes the line back out, if it does not fit on the screen.
const addLine = (box, text, style) => {
  const div = document.createElement("div");
  div.textContent = text;
  div.style.cssText = "line-height:1.25;margin-bottom:3px;" + style;
  box.appendChild(div);
  if (box.scrollHeight <= box.clientHeight) return true;
  div.remove();
  return false;
};

const render = () => {
  const box = document.getElementById("reminder");
  const sections = state.b64 ? parseSections(decode(state.b64)) : [];
  if (!sections.length) { addLine(box, "No reminders yet: add the GitHub token in the plugin settings.", HEADING); return; }
  const now = nowMinutes();
  const past = sections.filter((s) => s.minutes <= now);
  const start = sections.indexOf(past[past.length - 1] || sections[sections.length - 1]);
  // One flat list of lines: the current slot first, then the slots after it.
  const items = [];
  sections.forEach((unused, i) => {
    const section = sections[(start + i) % sections.length];
    items.push({ text: clock(section.minutes) + " " + section.title, style: i === 0 ? HEADING : HEADING_RULED });
    section.lines.forEach((line) => items.push({ text: line, style: BODY }));
  });
  items.every((item) => addLine(box, item.text, item.style));
};

// Bottom right corner: the date and time this screen was drawn, like "Sun 12/13·7:58pm".
const showDateTime = () => {
  const now = new Date();
  const weekday = now.toLocaleDateString("en-US", { timeZone: state.zone, weekday: "short" });
  const date = now.toLocaleDateString("en-US", { timeZone: state.zone, month: "numeric", day: "numeric" });
  const div = document.createElement("div");
  div.id = "corner";
  div.textContent = weekday + " " + date + "·" + clock(nowMinutes());
  div.style.cssText = FONT + ";" + BODY + ";position:fixed;right:14px;bottom:10px;padding:0 8px;font-weight:bold;color:#000;background:#fff";
  document.body.appendChild(div);
};

// Adds the temperature after the time, like "·52°F·11°C".
const showTemperature = (data) => {
  const f = data.current.temperature_2m;
  const c = (f - 32) * 5 / 9;
  document.getElementById("corner").textContent += "·" + Math.round(f) + "°F·" + Math.round(c) + "°C";
};

render();
showDateTime();
// If the weather service does not answer, the corner simply has no temperature.
fetch(WEATHER_URL).then((response) => response.json()).then(showTemperature).catch(() => {});
</script>













































































