# Part 8: Dashboards and Visualizations

---

## 8.1 Simple XML Dashboard Framework

Splunk's classic dashboard framework uses Simple XML — a declarative markup language for building dashboards.

### Basic Structure

```xml
<dashboard version="1.1" theme="dark">
  <label>My Dashboard</label>
  <description>Dashboard description here</description>

  <row>
    <panel>
      <title>Panel Title</title>
      <chart>
        <search>
          <query>index=web | timechart span=1h count by status</query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.legend.placement">bottom</option>
      </chart>
    </panel>
  </row>
</dashboard>
```

### Panel Types

| Panel Type | XML Tag | Purpose |
|-----------|---------|---------|
| Chart | `<chart>` | Line, bar, column, pie, area, scatter, bubble, gauge |
| Table | `<table>` | Tabular data display |
| Single Value | `<single>` | Single metric (count, average, etc.) |
| Map | `<map>` | Geographical visualization |
| Event | `<event>` | Raw event listing |
| HTML | `<html>` | Custom HTML content |
| Viz | `<viz>` | Custom visualizations from Splunkbase |

---

## 8.2 Chart Types and Configuration

### Line Chart

```xml
<chart>
  <search>
    <query>index=web | timechart span=1h count by host</query>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">line</option>
  <option name="charting.chart.nullValueMode">connect</option>
  <option name="charting.chart.showMarkers">true</option>
  <option name="charting.axisTitleX.text">Time</option>
  <option name="charting.axisTitleY.text">Request Count</option>
  <option name="charting.legend.placement">bottom</option>
  <option name="charting.legend.labelStyle.overflowMode">ellipsisEnd</option>
</chart>
```

### Bar / Column Chart

```xml
<chart>
  <search>
    <query>index=web | stats count by host | sort -count | head 10</query>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">bar</option>
  <option name="charting.chart.stackMode">stacked</option>
  <option name="charting.axisTitleX.text">Count</option>
  <option name="charting.axisTitleY.text">Host</option>
  <option name="charting.chart.showDataLabels">all</option>
</chart>
```

### Pie Chart

```xml
<chart>
  <search>
    <query>index=web | stats count by status</query>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">pie</option>
  <option name="charting.chart.showPercent">true</option>
  <option name="charting.chart.sliceCollapsingThreshold">0.01</option>
</chart>
```

### Single Value with Trend

```xml
<single>
  <search>
    <query>index=web status>=500 | stats count</query>
    <earliest>-1h</earliest>
    <latest>now</latest>
  </search>
  <option name="underLabel">Errors (Last Hour)</option>
  <option name="colorMode">block</option>
  <option name="rangeColors">["0x65a637","0xf8be34","0xd93f3c"]</option>
  <option name="rangeValues">[10,100]</option>
  <option name="useColors">true</option>
  <option name="trendDisplayMode">absolute</option>
  <option name="trendInterval">-1h</option>
</single>
```

### Gauge Visualizations

```xml
<!-- Radial Gauge -->
<chart>
  <search>
    <query>index=web | stats avg(response_time) AS avg_rt</query>
    <earliest>-1h</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">radialGauge</option>
  <option name="charting.chart.rangeValues">[0,200,500,1000,5000]</option>
  <option name="charting.gaugeColors">["0x65a637","0xf8be34","0xed8440","0xd93f3c"]</option>
</chart>

<!-- Filler Gauge -->
<chart>
  <search>
    <query>index=_internal source=*license_usage.log | stats sum(b) AS used | eval pct=round(used/53687091200*100,1)</query>
    <earliest>@d</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">fillerGauge</option>
  <option name="charting.chart.rangeValues">[0,70,85,100]</option>
  <option name="charting.gaugeColors">["0x65a637","0xf8be34","0xd93f3c"]</option>
</chart>
```

### Trellis Layout

Splits a visualization by a field into a grid of small multiples.

```xml
<chart>
  <search>
    <query>index=web | timechart span=1h count by host</query>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">line</option>
  <option name="trellis.enabled">1</option>
  <option name="trellis.splitBy">host</option>
  <option name="trellis.size">medium</option>
</chart>
```

---

## 8.3 Tokens

Tokens are variables that pass values between inputs, panels, and searches.

### Token Types

| Type | Setting | Description |
|------|---------|-------------|
| `default` | `<default>` | Initial value before any interaction |
| `set` | `<set token="name">value</set>` | Set when input changes |
| `unset` | `<unset token="name"/>` | Clear when condition met |

### Token Filters

| Filter | Syntax | Purpose |
|--------|--------|---------|
| String escape | `$token|s$` | Escapes for use in search strings |
| Numeric | `$token|n$` | Ensures numeric context |
| HTML escape | `$token|h$` | Escapes for HTML display |

### Form Inputs with Tokens

```xml
<form version="1.1" theme="dark">
  <label>Web Analytics Dashboard</label>

  <fieldset submitButton="true" autoRun="true">

    <!-- Time Picker -->
    <input type="time" token="time_range" searchWhenChanged="true">
      <label>Time Range</label>
      <default>
        <earliest>-24h@h</earliest>
        <latest>now</latest>
      </default>
    </input>

    <!-- Dropdown -->
    <input type="dropdown" token="selected_host" searchWhenChanged="true">
      <label>Host</label>
      <choice value="*">All Hosts</choice>
      <default>*</default>
      <search>
        <query>| tstats dc(_time) where index=web by host | sort host</query>
        <earliest>-24h</earliest>
        <latest>now</latest>
      </search>
      <fieldForLabel>host</fieldForLabel>
      <fieldForValue>host</fieldForValue>
    </input>

    <!-- Multiselect -->
    <input type="multiselect" token="selected_status" searchWhenChanged="true">
      <label>Status Codes</label>
      <choice value="*">All</choice>
      <default>*</default>
      <delimiter> OR </delimiter>
      <valuePrefix>status=</valuePrefix>
      <search>
        <query>index=web | stats count by status | sort status</query>
        <earliest>-24h</earliest>
        <latest>now</latest>
      </search>
      <fieldForLabel>status</fieldForLabel>
      <fieldForValue>status</fieldForValue>
    </input>

    <!-- Text Input -->
    <input type="text" token="search_filter">
      <label>Search Filter</label>
      <default>*</default>
    </input>

    <!-- Radio Buttons -->
    <input type="radio" token="chart_type" searchWhenChanged="true">
      <label>Chart Type</label>
      <choice value="line">Line</choice>
      <choice value="column">Column</choice>
      <choice value="area">Area</choice>
      <default>line</default>
    </input>

  </fieldset>

  <row>
    <panel>
      <chart>
        <search>
          <query>
            index=web host=$selected_host$ ($selected_status$) $search_filter$
            | timechart span=1h count by host
          </query>
          <earliest>$time_range.earliest$</earliest>
          <latest>$time_range.latest$</latest>
        </search>
        <option name="charting.chart">$chart_type$</option>
      </chart>
    </panel>
  </row>
</form>
```

### Cascading Inputs

```xml
<!-- First dropdown sets a token -->
<input type="dropdown" token="selected_index">
  <label>Index</label>
  <search>
    <query>| eventcount summarize=false index=* | dedup index | sort index</query>
  </search>
  <fieldForLabel>index</fieldForLabel>
  <fieldForValue>index</fieldForValue>
</input>

<!-- Second dropdown uses that token -->
<input type="dropdown" token="selected_sourcetype">
  <label>Sourcetype</label>
  <search>
    <query>| tstats count where index=$selected_index$ by sourcetype</query>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </search>
  <fieldForLabel>sourcetype</fieldForLabel>
  <fieldForValue>sourcetype</fieldForValue>
</input>
```

---

## 8.4 Drilldowns

### Simple Drilldown

```xml
<chart>
  <search>
    <query>index=web | stats count by host</query>
    <earliest>-24h</earliest>
    <latest>now</latest>
  </search>
  <option name="charting.chart">column</option>
  <drilldown>
    <set token="selected_drilldown_host">$click.value$</set>
  </drilldown>
</chart>

<!-- Panel that shows when drilldown is clicked -->
<row depends="$selected_drilldown_host$">
  <panel>
    <title>Details for $selected_drilldown_host$</title>
    <table>
      <search>
        <query>index=web host=$selected_drilldown_host$ | stats count by uri, status | sort -count</query>
        <earliest>-24h</earliest>
        <latest>now</latest>
      </search>
    </table>
  </panel>
</row>
```

### Link to Another Dashboard

```xml
<drilldown>
  <link target="_blank">
    /app/myapp/host_detail?form.host=$click.value$&amp;earliest=$earliest$&amp;latest=$latest$
  </link>
</drilldown>
```

### Conditional Drilldown

```xml
<drilldown>
  <condition field="host">
    <link>/app/myapp/host_detail?form.host=$click.value$</link>
  </condition>
  <condition field="status">
    <set token="filter_status">$click.value$</set>
  </condition>
  <condition>
    <!-- Default: do nothing -->
  </condition>
</drilldown>
```

---

## 8.5 Base Searches and Post-Process

Use a single base search with multiple post-process searches to improve dashboard performance.

```xml
<row>
  <panel>
    <!-- Base search (runs once) -->
    <table>
      <search id="base_web_search">
        <query>index=web earliest=-24h | stats count, avg(response_time) AS avg_rt, sum(bytes) AS total_bytes by host, status</query>
        <earliest>-24h</earliest>
        <latest>now</latest>
      </search>
    </table>
  </panel>
</row>

<row>
  <panel>
    <title>Error Count by Host</title>
    <chart>
      <!-- Post-process of base search -->
      <search base="base_web_search">
        <query>where status >= 500 | stats sum(count) AS errors by host | sort -errors</query>
      </search>
      <option name="charting.chart">column</option>
    </chart>
  </panel>

  <panel>
    <title>Average Response Time</title>
    <single>
      <search base="base_web_search">
        <query>stats avg(avg_rt) AS overall_avg | eval overall_avg = round(overall_avg, 0)</query>
      </search>
      <option name="underLabel">Avg Response Time (ms)</option>
    </single>
  </panel>

  <panel>
    <title>Total Data Transferred</title>
    <single>
      <search base="base_web_search">
        <query>stats sum(total_bytes) AS bytes | eval gb = round(bytes/1024/1024/1024, 2)</query>
      </search>
      <option name="underLabel">Total GB Transferred</option>
      <option name="field">gb</option>
    </single>
  </panel>
</row>
```

---

## 8.6 Dashboard Studio (JSON-Based)

Dashboard Studio is Splunk's modern dashboard framework replacing Simple XML. It uses JSON and provides absolute positioning, enhanced visualizations, and chained searches.

### Key Differences from Simple XML

| Feature | Simple XML | Dashboard Studio |
|---------|-----------|-----------------|
| Layout | Grid-based (rows/panels) | Absolute positioning |
| Markup | XML | JSON |
| Tokens | `$token$` syntax | `$token$` + conditions |
| Visualizations | Standard chart types | Enhanced + custom |
| Inputs | Form-level fieldset | Canvas-level inputs |
| Images/Shapes | Limited | Full support |
| Backgrounds | Limited | Custom backgrounds |

### Dashboard Studio JSON Structure

```json
{
  "visualizations": {
    "viz_error_count": {
      "type": "splunk.singlevalue",
      "options": {
        "majorColor": "#dc4e41",
        "backgroundColor": "transparent",
        "sparklineDisplay": "below",
        "trendDisplay": "percent",
        "unit": "errors"
      },
      "dataSources": {
        "primary": "ds_error_count"
      },
      "title": "Errors (Last Hour)"
    },
    "viz_timechart": {
      "type": "splunk.line",
      "options": {
        "xAxisTitleText": "Time",
        "yAxisTitleText": "Count",
        "legendDisplay": "bottom"
      },
      "dataSources": {
        "primary": "ds_timechart"
      },
      "title": "Requests Over Time"
    }
  },
  "dataSources": {
    "ds_error_count": {
      "type": "ds.search",
      "options": {
        "query": "index=web status>=500 | stats count",
        "queryParameters": {
          "earliest": "-1h",
          "latest": "now"
        }
      }
    },
    "ds_timechart": {
      "type": "ds.search",
      "options": {
        "query": "index=web | timechart span=5m count by status",
        "queryParameters": {
          "earliest": "-24h",
          "latest": "now"
        }
      }
    }
  },
  "inputs": {
    "input_timerange": {
      "type": "input.timerange",
      "options": {
        "token": "time",
        "defaultValue": "-24h,now"
      },
      "title": "Time Range"
    }
  },
  "layout": {
    "type": "absolute",
    "options": {
      "width": 1440,
      "height": 900
    },
    "structure": [
      {
        "item": "viz_error_count",
        "type": "block",
        "position": { "x": 20, "y": 80, "w": 300, "h": 150 }
      },
      {
        "item": "viz_timechart",
        "type": "block",
        "position": { "x": 340, "y": 80, "w": 1080, "h": 400 }
      },
      {
        "item": "input_timerange",
        "type": "input",
        "position": { "x": 20, "y": 20, "w": 300, "h": 50 }
      }
    ]
  },
  "title": "Web Operations Dashboard",
  "description": "Real-time web operations monitoring"
}
```

---

## 8.7 Complete Working Dashboard Examples

### Infrastructure Monitoring Dashboard

```xml
<form version="1.1" theme="dark">
  <label>Infrastructure Monitoring</label>
  <description>Server health overview</description>

  <fieldset submitButton="false" autoRun="true">
    <input type="time" token="time" searchWhenChanged="true">
      <label>Time Range</label>
      <default>
        <earliest>-4h@m</earliest>
        <latest>now</latest>
      </default>
    </input>
    <input type="dropdown" token="host_filter" searchWhenChanged="true">
      <label>Host</label>
      <choice value="*">All</choice>
      <default>*</default>
      <search>
        <query>| tstats count where index=os by host</query>
        <earliest>-24h</earliest>
        <latest>now</latest>
      </search>
      <fieldForLabel>host</fieldForLabel>
      <fieldForValue>host</fieldForValue>
    </input>
  </fieldset>

  <row>
    <panel>
      <title>Active Hosts</title>
      <single>
        <search>
          <query>| tstats dc(host) where index=os host=$host_filter$</query>
          <earliest>$time.earliest$</earliest>
          <latest>$time.latest$</latest>
        </search>
        <option name="underLabel">Reporting Hosts</option>
        <option name="colorMode">block</option>
        <option name="useColors">true</option>
        <option name="rangeColors">["0xd93f3c","0x65a637"]</option>
        <option name="rangeValues">[1]</option>
      </single>
    </panel>
    <panel>
      <title>Avg CPU %</title>
      <single>
        <search>
          <query>index=os sourcetype=cpu host=$host_filter$ | stats avg(pctUsed) AS avg_cpu | eval avg_cpu=round(avg_cpu,1)</query>
          <earliest>$time.earliest$</earliest>
          <latest>$time.latest$</latest>
        </search>
        <option name="underLabel">Average CPU Utilization</option>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x65a637","0xf8be34","0xd93f3c"]</option>
        <option name="rangeValues">[70,90]</option>
        <option name="useColors">true</option>
        <option name="unit">%</option>
      </single>
    </panel>
    <panel>
      <title>Avg Memory %</title>
      <single>
        <search>
          <query>index=os sourcetype=vmstat host=$host_filter$ | stats avg(memUsedPct) AS avg_mem | eval avg_mem=round(avg_mem,1)</query>
          <earliest>$time.earliest$</earliest>
          <latest>$time.latest$</latest>
        </search>
        <option name="underLabel">Average Memory Utilization</option>
        <option name="colorMode">block</option>
        <option name="rangeColors">["0x65a637","0xf8be34","0xd93f3c"]</option>
        <option name="rangeValues">[70,90]</option>
        <option name="useColors">true</option>
        <option name="unit">%</option>
      </single>
    </panel>
  </row>

  <row>
    <panel>
      <title>CPU Utilization Over Time</title>
      <chart>
        <search>
          <query>index=os sourcetype=cpu host=$host_filter$ | timechart span=5m avg(pctUsed) by host</query>
          <earliest>$time.earliest$</earliest>
          <latest>$time.latest$</latest>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.axisTitleY.text">CPU %</option>
        <option name="charting.legend.placement">bottom</option>
        <option name="charting.chart.nullValueMode">connect</option>
      </chart>
    </panel>
    <panel>
      <title>Disk Utilization by Host</title>
      <chart>
        <search>
          <query>index=os sourcetype=df host=$host_filter$ | stats latest(UsePct) AS disk_pct by host, mount | sort -disk_pct</query>
          <earliest>$time.earliest$</earliest>
          <latest>$time.latest$</latest>
        </search>
        <option name="charting.chart">bar</option>
        <option name="charting.axisTitleX.text">Disk %</option>
        <option name="charting.chart.stackMode">stacked</option>
      </chart>
    </panel>
  </row>
</form>
```

---

## 8.8 Dashboard Best Practices

1. **Use base searches**: Run one broad search, then post-process for each panel.
2. **Limit real-time**: Use `earliest=-5m` with auto-refresh instead of true real-time searches.
3. **Use tstats where possible**: For panels that only need indexed metadata.
4. **Set appropriate time ranges**: Don't default to 24h if 1h is sufficient.
5. **Limit the number of panels**: 8–12 panels per dashboard is a good maximum.
6. **Use scheduled reports**: For expensive queries, schedule them and display from summary index.
7. **Enable acceleration**: For data model-based dashboards.
8. **Progressive disclosure**: Use drilldowns to show detail rather than loading everything upfront.

---

*Next: [Part 9 — Alerting and Automation](09-alerting-and-automation.md)*
