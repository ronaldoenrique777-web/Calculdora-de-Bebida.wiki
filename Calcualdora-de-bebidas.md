import streamlit as st
import math

st.set_page_config(
    page_title="Calculadora de Bebidas",
    page_icon="🥤"
)

st.title("🥤 Calculadora de Producción")

# =========================
# DATOS DE PRODUCCIÓN
# =========================

st.header("Datos de la mezcla")

jarabe = st.number_input(
    "Cantidad de jarabe (litros)",
    min_value=0.0,
    value=100.0,
    step=10.0
)

relacion = st.number_input(
    "Relación agua : jarabe",
    min_value=0.01,
    value=5.4,
    step=0.1
)

# =========================
# ENVASE
# =========================

st.header("Presentación")

presentacion_ml = st.number_input(
    "Contenido del envase (ml)",
    min_value=1.0,
    value=500.0,
    step=50.0
)

# =========================
# EMPAQUE
# =========================

st.header("Empaque")

envases_caja = st.number_input(
    "Envases por caja",
    min_value=1,
    value=24,
    step=1
)

cajas_tarima = st.number_input(
    "Cajas por tarima",
    min_value=1,
    value=60,
    step=1
)

# =========================
# MERMA
# =========================

st.header("Merma")

merma = st.number_input(
    "Merma de producción (%)",
    min_value=0.0,
    max_value=100.0,
    value=0.0,
    step=0.5
)

# =========================
# CALCULO
# =========================

if st.button("CALCULAR PRODUCCIÓN"):

    # Agua necesaria
    agua = jarabe * relacion

    # Volumen total
    volumen_total = jarabe + agua

    # Aplicar merma
    volumen_util = volumen_total * (1 - merma / 100)

    # Litros por envase
    litros_envase = presentacion_ml / 1000

    # Envases
    envases = math.floor(volumen_util / litros_envase)

    # Cajas
    cajas = math.ceil(envases / envases_caja)

    # Tarimas
    tarimas = math.ceil(cajas / cajas_tarima)

    # =========================
    # RESULTADOS
    # =========================

    st.success("Cálculo realizado")

    col1, col2 = st.columns(2)

    with col1:
        st.metric(
            "Jarabe",
            f"{jarabe:,.2f} L"
        )

        st.metric(
            "Agua necesaria",
            f"{agua:,.2f} L"
        )

        st.metric(
            "Volumen total",
            f"{volumen_total:,.2f} L"
        )

    with col2:
        st.metric(
            "Envases",
            f"{envases:,}"
        )

        st.metric(
            "Cajas",
            f"{cajas:,}"
        )

        st.metric(
            "Tarimas",
            f"{tarimas:,}"
        )

    st.divider()

    st.subheader("Detalle")

    st.write(f"🥤 Relación: **{relacion} : 1**")
    st.write(f"🍯 Jarabe: **{jarabe:,.2f} L**")
    st.write(f"💧 Agua necesaria: **{agua:,.2f} L**")
    st.write(f"🧪 Bebida total: **{volumen_total:,.2f} L**")
    st.write(f"📦 Presentación: **{presentacion_ml:,.0f} ml**")
    st.write(f"🔢 Envases: **{envases:,}**")
    st.write(f"📦 Cajas: **{cajas:,}**")
    st.write(f"🚛 Tarimas: **{tarimas:,}**")
