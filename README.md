import streamlit as st
import pandas as pd
from datetime import datetime, timedelta
from collections import defaultdict
import json

st.set_page_config(page_title="Fifth Signal Clone • Dashboard", layout="wide")
st.title("📡 Fifth Signal Clone — Transparent Convergence Dashboard")
st.caption("Multi-signal options alerts • Public ledger • Full transparency")

# ====================== CORE LOGIC ======================
TIME_WINDOW_DAYS = 7
MIN_CONVERGENCE = 3
LEDGER_FILE = "fifth_signal_ledger.csv"

def detect_insider_clusters():
    return [
        {"ticker": "NVDA", "type": "insider_buy_cluster", "strength": 0.85, 
         "timestamp": datetime.now() - timedelta(days=2), 
         "details": "3+ insiders bought in last 5 days"},
        {"ticker": "PLTR", "type": "insider_buy_cluster", "strength": 0.72,
         "timestamp": datetime.now() - timedelta(days=1),
         "details": "Cluster of Form 4 purchases"}
    ]

def detect_congressional_trades():
    return [
        {"ticker": "NVDA", "type": "congressional_buy", "strength": 0.65,
         "timestamp": datetime.now() - timedelta(days=3),
         "details": "Senator bought NVDA recently"}
    ]

def detect_gov_contracts():
    return [
        {"ticker": "LMT", "type": "gov_contract_win", "strength": 0.92,
         "timestamp": datetime.now() - timedelta(days=4),
         "details": "Large DoD contract award"}
    ]

def detect_unusual_options():
    return [
        {"ticker": "COIN", "type": "unusual_options_call_sweep", "strength": 0.78,
         "timestamp": datetime.now() - timedelta(days=1),
         "details": "Large call sweep, high Vol/OI"}
    ]

def find_convergences(all_signals):
    ticker_groups = defaultdict(list)
    for sig in all_signals:
        ticker_groups[sig["ticker"]].append(sig)
    
    alerts = []
    for ticker, signals in ticker_groups.items():
        recent = [s for s in signals if (datetime.now() - s["timestamp"]).days <= TIME_WINDOW_DAYS]
        if not recent: continue
        unique_types = set(s["type"] for s in recent)
        if len(unique_types) >= MIN_CONVERGENCE:
            alerts.append({
                "ticker": ticker,
                "convergence_count": len(unique_types),
                "signal_types": list(unique_types),
                "signals": recent,
                "timestamp": datetime.now(),
                "bias": "bullish" if any("buy" in s["type"] or "call" in s["type"] for s in recent) else "bearish"
            })
    return alerts

def generate_options_alert(conv):
    ticker = conv["ticker"]
    bias = conv["bias"]
    entry_price = 150.0 if ticker == "NVDA" else 80.0
    target_pct = 0.40 if bias == "bullish" else 0.35
    
    return {
        "id": f"ALERT-{datetime.now().strftime('%Y%m%d%H%M')}-{ticker}",
        "ticker": ticker,
        "direction": bias.upper(),
        "option_type": "CALL" if bias == "bullish" else "PUT",
        "suggested_contract": f"{ticker} {'CALL' if bias == 'bullish' else 'PUT'} (near ATM, 30-60 DTE)",
        "entry_approx": f"~${entry_price}",
        "target": f"+{int(target_pct*100)}%",
        "stop": f"{int(-70)}% max loss",
        "risk_rule": "Max 1% account risk per trade",
        "thesis": f"Convergence of {conv['convergence_count']} signals: {', '.join(conv['signal_types'])}",
        "timestamp": conv["timestamp"].strftime("%Y-%m-%d %H:%M"),
        "status": "OPEN"
    }

def load_ledger():
    try:
        df = pd.read_csv(LEDGER_FILE)
        if "result_pct" in df.columns:
            df["result_pct"] = pd.to_numeric(df["result_pct"], errors="coerce")
        return df
    except:
        return pd.DataFrame(columns=["id", "ticker", "entry", "exit", "result_pct", "status", "closed_date"])

def save_ledger(df):
    df.to_csv(LEDGER_FILE, index=False)

# ====================== SIDEBAR ======================
st.sidebar.header("⚙️ Controls")
if st.sidebar.button("🔄 Run Full Scanner", type="primary", use_container_width=True):
    with st.spinner("Scanning for convergences..."):
        all_signals = []
        all_signals.extend(detect_insider_clusters())
        all_signals.extend(detect_congressional_trades())
        all_signals.extend(detect_gov_contracts())
        all_signals.extend(detect_unusual_options())
        
        convergences = find_convergences(all_signals)
        new_alerts = [generate_options_alert(c) for c in convergences]
        st.session_state["latest_alerts"] = new_alerts
        st.success(f"Found {len(new_alerts)} new alerts!")

st.sidebar.markdown("---")
st.sidebar.info("**Transparency Mode** — Every trade and result is logged publicly.")

# ====================== MAIN TABS ======================
tab1, tab2, tab3, tab4 = st.tabs(["📊 Overview", "🚨 Alerts", "📜 Ledger", "📈 Signals"])

with tab1:
    st.header("Dashboard Overview")
    ledger = load_ledger()
    
    col1, col2, col3, col4 = st.columns(4)
    with col1: st.metric("Total Trades", len(ledger))
    with col2:
        closed = ledger[ledger["status"] == "CLOSED"]
        win_rate = (closed["result_pct"] > 0).mean() * 100 if len(closed) > 0 else 0
        st.metric("Win Rate", f"{win_rate:.1f}%")
    with col3:
        total_pnl = closed["result_pct"].sum() if len(closed) > 0 else 0
        st.metric("Cumulative P&L %", f"{total_pnl:.1f}%")
    with col4:
        st.metric("Open Trades", len(ledger[ledger["status"] == "OPEN"]))
    
    if "latest_alerts" in st.session_state and st.session_state["latest_alerts"]:
        st.subheader("Latest Alerts")
        for alert in st.session_state["latest_alerts"]:
            with st.expander(f"🚨 {alert['ticker']} — {alert['direction']}"):
                st.json(alert)

with tab2:
    st.header("Open Alerts")
    if "latest_alerts" in st.session_state:
        for alert in st.session_state["latest_alerts"]:
            st.markdown(f"### {alert['ticker']} — {alert['direction']}")
            st.write(f"**Option**: {alert['option_type']} | **Target**: {alert['target']} | **Stop**: {alert['stop']}")
            st.write(alert["thesis"])
            st.caption(alert["timestamp"])
            st.divider()
    else:
        st.info("Run the scanner from the sidebar.")

with tab3:
    st.header("📜 Public Ledger")
    ledger = load_ledger()
    if not ledger.empty:
        filtered = ledger
        st.dataframe(filtered, use_container_width=True, hide_index=True)
        
        if st.button("📥 Export CSV"):
            csv = filtered.to_csv(index=False)
            st.download_button("Download", csv, "ledger.csv", "text/csv")
    else:
        st.info("No trades yet. Run the scanner.")

with tab4:
    st.header("Signals Explorer")
    if "latest_alerts" in st.session_state:
        all_sigs = []
        for a in st.session_state["latest_alerts"]:
            all_sigs.extend(a.get("signals", []))
        if all_sigs:
            sig_df = pd.DataFrame(all_sigs)
            st.bar_chart(sig_df["type"].value_counts())
            st.dataframe(sig_df, use_container_width=True)

st.caption("Fifth Signal Clone • Transparent & Open Source • Add real APIs for production")
