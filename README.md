# app.py
import streamlit as st
import pandas as pd
import plotly.express as px

# --- Page setup ---
st.set_page_config(page_title="MRF Waste Monitoring Dashboard", layout="wide")
st.title("♻️ Material Recovery Facility (MRF) Waste Monitoring Dashboard")

# --- Upload Excel File ---
uploaded_file = st.file_uploader("Upload MRF Waste Monitoring Excel File (.xlsx)", type=["xlsx"])

if uploaded_file:
    # Read Excel
    df = pd.read_excel(uploaded_file)

    # Basic cleaning
    df.columns = df.columns.str.strip()

    st.success("✅ Data successfully loaded!")
    st.write("### Raw Data Preview")
    st.dataframe(df, use_container_width=True)

    # --- KPI Metrics ---
    total_waste = df["Total Waste Collected (kg)"].sum()
    recycled = df["Waste Recycled (kg)"].sum()
    composted = df["Waste Composted (kg)"].sum()
    diverted = df["Waste Diverted from Landfill (kg)"].sum()
    landfill = df["Residual Waste to Landfill (kg)"].sum()
    methane_reduction = df["Methane Emission Reduction (kg CO₂e)"].sum()

    col1, col2, col3, col4, col5, col6 = st.columns(6)
    col1.metric("Total Waste Collected (kg)", f"{total_waste:,.0f}")
    col2.metric("Waste Recycled (kg)", f"{recycled:,.0f}")
    col3.metric("Waste Composted (kg)", f"{composted:,.0f}")
    col4.metric("Landfill Diversion (kg)", f"{diverted:,.0f}")
    col5.metric("Residual to Landfill (kg)", f"{landfill:,.0f}")
    col6.metric("Methane Reduction (kg CO₂e)", f"{methane_reduction:,.0f}")

    # --- Charts Section ---
    st.markdown("### 📈 Waste Composition Overview")
    waste_types = ["Plastic (kg)", "Paper (kg)", "Glass (kg)", "Metal (kg)", "Textiles (kg)", "E-waste (kg)", "Others (kg)"]
    waste_sums = df[waste_types].sum().reset_index()
    waste_sums.columns = ["Waste Type", "Quantity (kg)"]

    fig_pie = px.pie(waste_sums, names="Waste Type", values="Quantity (kg)", title="Dry Waste Composition")
    st.plotly_chart(fig_pie, use_container_width=True)

    st.markdown("### ♻️ Waste Management Trends Over Time")
    fig_line = px.line(
        df,
        x="Date / Month",
        y=["Total Waste Collected (kg)", "Waste Recycled (kg)", "Waste Composted (kg)", "Residual Waste to Landfill (kg)"],
        markers=True,
        title="Monthly Waste Management Trends"
    )
    st.plotly_chart(fig_line, use_container_width=True)

    # --- Efficiency charts ---
    st.markdown("### ⚙️ Efficiency Indicators")
    if "Recycling Efficiency (%)" in df.columns and "Landfill Diversion Rate (%)" in df.columns:
        fig_eff = px.bar(
            df,
            x="Date / Month",
            y=["Recycling Efficiency (%)", "Landfill Diversion Rate (%)", "Segregation Efficiency (%)"],
            barmode="group",
            title="Efficiency Performance Over Time"
        )
        st.plotly_chart(fig_eff, use_container_width=True)

else:
    st.info("👆 Please upload your Excel sheet to view the dashboard.")

# Footer
st.markdown("---")
st.caption("Developed for Material Recovery Facility Monitoring • Powered by Streamlit & Plotly")
