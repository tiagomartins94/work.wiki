import dash_ag_grid as dag
from dash import Dash, html, Output, Input, State
import pandas as pd
import numpy as np
import dash_bootstrap_components as dbc
import dash

# ----------------------------
# App
# ----------------------------
app = dash.Dash(
    external_stylesheets=[dbc.themes.BOOTSTRAP, dbc.icons.BOOTSTRAP]
)

# ----------------------------
# Styles
# ----------------------------
brand = "#00b894"

HEADER_STYLE = {
    "display": "flex",
    "alignItems": "center",
    "padding": "0.75rem 1rem",
    "minHeight": "65px"
}

LOGO = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSJyL4lG84EPRtPrN1wWTkvfbmbuK5v0HFPMw&s"
USERNAME = "https://img.freepik.com/free-photo/portrait-white-man-isolated_53876-40306.jpg"

# ----------------------------
# Navbar
# ----------------------------
navbar = dbc.Navbar(
    dbc.Container(
        [
            html.A(
                html.Img(src=LOGO, height="27px"),
                href="#",
                className="d-flex align-items-center",
            ),
            dbc.Row(
                [
                    dbc.Col(
                        html.Span("Username", style={"fontWeight": "600", "color": "white"}),
                        width="auto",
                        className="d-flex align-items-center",
                    ),
                    dbc.Col(
                        html.Img(
                            src=USERNAME,
                            style={
                                "width": "30px",
                                "height": "30px",
                                "borderRadius": "50%",
                                "objectFit": "cover",
                            },
                        ),
                        width="auto",
                        className="d-flex align-items-center",
                    ),
                ],
                align="center",
                className="g-2",
            ),
        ],
        fluid=True,
        className="px-2 px-md-3 px-lg-5",
    ),
    color=brand,
    style={"height": "50px"},
)

# ----------------------------
# Dataset
# ----------------------------
N = 100_000
df = pd.DataFrame({
    "CustomerID": range(1, N+1),
    "Name": [f"Customer {i}" for i in range(1, N+1)],
    "Country": np.random.choice(["USA", "UK", "France", "Germany"], N),
    "Age": np.random.randint(18, 80, N),
    "JoinDate": pd.to_datetime("2020-01-01") + pd.to_timedelta(np.random.randint(0, 1000, N), unit='D'),
    "Spending": np.round(np.random.uniform(100, 10000, N), 2)
})

columnDefs = []
for col in df.columns:
    col_def = {"field": col, "resizable": True, "sortable": True, "filter": True}
    if pd.api.types.is_numeric_dtype(df[col]):
        col_def["filter"] = "agNumberColumnFilter"
    elif pd.api.types.is_datetime64_any_dtype(df[col]):
        col_def["filter"] = "agDateColumnFilter"
    columnDefs.append(col_def)

DEFAULT_TOTAL_ROWS = 1000
DEFAULT_PAGE_SIZE = 50

# ----------------------------
# Layout
# ----------------------------
table = dbc.Container([
    dbc.Row([

        # Sidebar
        dbc.Col(
            dbc.Card([
                dbc.CardHeader(
                    html.H6("Menu", className="m-0"),
                    style=HEADER_STYLE
                ),
                dbc.CardBody(
                    dbc.ButtonGroup(
                        [
                            dbc.Button([html.I(className="bi bi-info-circle me-2"), "Settings"], color="light", className="w-100 text-start"),
                            dbc.Button([html.I(className="bi bi-download me-2"), "Download"], color="light", className="w-100 text-start"),
                            dbc.Button([html.I(className="bi bi-graph-up me-2"), "Analytics"], color="light", className="w-100 text-start"),
                            dbc.Button([html.I(className="bi bi-people me-2"), "Users"], color="light", className="w-100 text-start"),
                        ],
                        vertical=True,
                        size="sm",
                        className="w-100"
                    )
                )
            ], className="mt-3"),
            xs=12, md=12, lg=3, xl=2
        ),

        # Grid area
        dbc.Col(
            dbc.Card([

                # Header controls
                # Header controls
                dbc.CardHeader(
                    dbc.Row([
                        dbc.Col(
                            dbc.Button("Clear Filters", id="clear-filters", color="dark", size="sm"),
                            xs=12, md=6, lg=2,
                            className="d-flex align-items-center justify-content-start"
                        ),
                    ], className="g-2 w-100", align="center"),
                    style=HEADER_STYLE
                ),


                # Grid
                dbc.CardBody(
                    dag.AgGrid(
                        id="grid",
                        columnDefs=columnDefs,
                        rowData=df.head(DEFAULT_TOTAL_ROWS).copy().assign(
                            JoinDate=lambda x: x["JoinDate"].dt.strftime("%Y-%m-%d")
                        ).to_dict("records"),
                        columnSize=None,
                        defaultColDef={
                            "resizable": True,
                            "sortable": True,
                            "filter": True,
                            "minWidth": 120
                        },
                        dashGridOptions={
                            "pagination": True,
                            "paginationPageSize": DEFAULT_PAGE_SIZE,
                            "alwaysShowHorizontalScroll": True,
                            "paginationStartPage": 0
                        },
                        style={
                            "height": "calc(100vh - 220px)",
                            "width": "100%"
                        }
                    )
                ),

                # Clear filters button
                dbc.CardFooter(
                )

            ], className="mt-3"),
            xs=12, md=12, lg=9, xl=10
        )

    ])
], fluid=True)

app.layout = html.Div([navbar, table])

# ----------------------------
# Callbacks
# ----------------------------
@app.callback(
    Output("grid", "filterModel"),
    Input("clear-filters", "n_clicks")
)
def clear_filters(n):
    if n:
        return {}
    return dash.no_update

@app.callback(
    Output("grid", "dashGridOptions"),
    Output("current-page", "children"),
    Input("page-size-select", "value"),
    State("grid", "dashGridOptions"),
)
def update_grid(page_size, prev_clicks, next_clicks, current_options):
    if not current_options:
        current_options = {"pagination": True, "paginationPageSize": page_size, "alwaysShowHorizontalScroll": True, "paginationStartPage": 0}

    page = current_options.get("paginationStartPage", 0)
    ctx = dash.callback_context

    if ctx.triggered:
        btn_id = ctx.triggered[0]["prop_id"].split(".")[0]
        if btn_id == "next-page":
            page += 1
        elif btn_id == "prev-page":
            page -= 1

    # Limit page to total
    total_pages = (len(df) - 1) // page_size + 1
    page = max(0, min(page, total_pages - 1))

    current_options["paginationPageSize"] = page_size
    current_options["paginationStartPage"] = page

    page_text = f"Page {page + 1} of {total_pages}"
    return current_options, page_text

# ----------------------------
if __name__ == "__main__":
    app.run(debug=True)
