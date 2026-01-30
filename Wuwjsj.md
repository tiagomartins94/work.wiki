from dash import Dash, html
import dash_table
import pandas as pd

df = pd.DataFrame({
    "ID": ["001"] * 4,
    "Name": ["Martin"] * 4,
    "Status": ["Paid", "Pending", "Rejected", "Paid"]
})

app = Dash(__name__)

app.layout = html.Div(
    className="page-container",
    children=[
        dash_table.DataTable(
            id="data-table",
            data=df.to_dict("records"),
            columns=[{"name": i, "id": i} for i in df.columns],
            page_size=5,
            className="custom-table",

            style_data_conditional=[
                {
                    "if": {"filter_query": '{Status} = "Paid"', "column_id": "Status"},
                    "backgroundColor": "#d4edda",
                    "color": "#155724",
                    "borderRadius": "12px",
                    "textAlign": "center",
                    "fontWeight": "600",
                },
                {
                    "if": {"filter_query": '{Status} = "Pending"', "column_id": "Status"},
                    "backgroundColor": "#d1ecf1",
                    "color": "#0c5460",
                    "borderRadius": "12px",
                    "textAlign": "center",
                    "fontWeight": "600",
                },
                {
                    "if": {"filter_query": '{Status} = "Rejected"', "column_id": "Status"},
                    "backgroundColor": "#f8d7da",
                    "color": "#721c24",
                    "borderRadius": "12px",
                    "textAlign": "center",
                    "fontWeight": "600",
                },
            ],
        )
    ],
)

if __name__ == "__main__":
    app.run_server(debug=True)