import dash
from dash import Dash, dcc, html, dash_table, Input, Output
import pandas as pd

# -----------------------
# Dados de exemplo
# -----------------------
df = pd.DataFrame({
    "cidade": ["Lisboa", "Porto", "Braga", "Coimbra", "Faro", "Aveiro", "Évora", "Viseu"],
    "pais": ["Portugal"] * 8,
    "populacao": [504718, 237591, 193333, 143396, 118181, 80000, 56000, 99000],
    "regiao": ["Lisboa", "Norte", "Norte", "Centro", "Algarve", "Centro", "Alentejo", "Centro"]
})

# -----------------------
# App
# -----------------------
app = Dash(__name__)

app.layout = html.Div(
    style={"fontFamily": "Arial", "padding": "20px", "backgroundColor": "#f5f7fa"},
    children=[

        html.H2("Tabela com Filtros Personalizados"),

        # ---- ZONA DE FILTROS ----
        html.Div(
            style={
                "display": "grid",
                "gridTemplateColumns": "1fr 1fr 1fr",
                "gap": "15px",
                "marginBottom": "20px"
            },
            children=[

                html.Div([
                    html.Label("Pesquisar cidade"),
                    dcc.Input(
                        id="filtro-cidade",
                        type="text",
                        placeholder="Ex: Lis...",
                        style={"width": "100%", "padding": "8px"}
                    )
                ]),

                html.Div([
                    html.Label("Filtrar por região"),
                    dcc.Dropdown(
                        id="filtro-regiao",
                        options=[{"label": r, "value": r} for r in sorted(df["regiao"].unique())],
                        multi=True,
                        placeholder="Selecionar regiões"
                    )
                ]),

                html.Div([
                    html.Label("Intervalo de população"),
                    dcc.RangeSlider(
                        id="filtro-pop",
                        min=df["populacao"].min(),
                        max=df["populacao"].max(),
                        step=10000,
                        value=[df["populacao"].min(), df["populacao"].max()],
                        tooltip={"placement": "bottom"}
                    )
                ])
            ]
        ),

        # ---- TABELA ----
        dash_table.DataTable(
            id="tabela",
            columns=[
                {"name": "Cidade", "id": "cidade"},
                {"name": "País", "id": "pais"},
                {"name": "População", "id": "populacao", "type": "numeric"},
                {"name": "Região", "id": "regiao"},
            ],
            data=df.to_dict("records"),
            page_size=5,
            style_table={"overflowX": "auto"},
            style_cell={
                "padding": "10px",
                "textAlign": "left",
                "backgroundColor": "white"
            },
            style_header={
                "backgroundColor": "#e1e5eb",
                "fontWeight": "bold"
            },
            style_data_conditional=[
                {
                    "if": {"filter_query": "{populacao} > 300000", "column_id": "populacao"},
                    "color": "crimson",
                    "fontWeight": "bold"
                }
            ]
        )
    ]
)

# -----------------------
# CALLBACK DE FILTRO
# -----------------------
@app.callback(
    Output("tabela", "data"),
    Input("filtro-cidade", "value"),
    Input("filtro-regiao", "value"),
    Input("filtro-pop", "value")
)
def atualizar_tabela(texto_cidade, regioes, intervalo_pop):
    dff = df.copy()

    # Filtro por texto
    if texto_cidade:
        dff = dff[dff["cidade"].str.contains(texto_cidade, case=False, na=False)]

    # Filtro por região
    if regioes:
        dff = dff[dff["regiao"].isin(regioes)]

    # Filtro por população
    min_pop, max_pop = intervalo_pop
    dff = dff[(dff["populacao"] >= min_pop) & (dff["populacao"] <= max_pop)]

    return dff.to_dict("records")


# -----------------------
# RUN
# -----------------------
if __name__ == "__main__":
    app.run_server(debug=True)