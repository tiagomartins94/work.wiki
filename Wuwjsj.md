import dash
from dash import Dash, html
import dash_table
import pandas as pd

# Sample data
data = {
    "ID": ["001"] * 8,
    "Name": ["Martin"] * 8,
    "Company": ["Total France"] * 8,
    "Sales": ["Sale 0238"] * 8,
    "Date": ["27/10/2018 - 16:43"] * 8,
    "Status": [
        "Paid", "Paid", "Pending", "Rejected",
        "Paid", "Pending", "Rejected", "Paid"
    ],
}

df = pd.DataFrame(data)

app = Dash(__name__)

app.layout = html.Div(
    className="page-container",
    children=[
        dash_table.DataTable(
            id="data-table",
            columns=[{"name": col, "id": col} for col in df.columns],
            data=df.to_dict("records"),

            page_size=5,
            page_action="native",

            className="custom-table",

            style_as_list_view=True,

            style_cell={
                "textAlign": "left"
            },

            style_data_conditional=[
                {"if": {"filter_query": '{Status} = "Paid"', "column_id": "Status"},
                 "className": "status-paid"},
                {"if": {"filter_query": '{Status} = "Pending"', "column_id": "Status"},
                 "className": "status-pending"},
                {"if": {"filter_query": '{Status} = "Rejected"', "column_id": "Status"},
                 "className": "status-rejected"},
            ],
        )
    ],
)

if __name__ == "__main__":
    app.run_server(debug=True)