# churn_analysis.py
This Python script analyzes customer subscription data to spot why users cancel. It checks login activity, engagement, support tickets, and payment issues, compares active vs. churned users, finds top churn reasons, and prints retention tips and summary reports for easy GitHub sharing.
import pandas as pd


def analyze_churn(df: pd.DataFrame) -> dict:
    """Analyze subscription data to identify churn patterns and retention actions."""
    data = df.copy()
    data["is_churned"] = data["status"].str.strip().str.lower().eq("cancelled")

    overall_churn_rate = round(data["is_churned"].mean() * 100, 2)

    # Compare average activity, engagement, support tickets, and failed payments
    comparison = (
        data.groupby("is_churned")[
            ["logins_last_30d", "features_used", "support_tickets", "failed_payments", "monthly_fee_inr"]
        ]
        .mean()
        .round(2)
    )

    # Churn rate by plan and billing cycle
    by_plan = (
        data.groupby(["plan", "billing_cycle"])["is_churned"]
        .agg(total_users="count", churn_rate=lambda s: round(s.mean() * 100, 2))
        .reset_index()
    )

    # Simple risk flag for active users showing early warning signs
    active_mask = ~data["is_churned"]
    at_risk = data[
        active_mask
        & (
            (data["logins_last_30d"] <= 3)
            | (data["support_tickets"] >= 3)
            | (data["failed_payments"] >= 1)
        )
    ][["customer_id", "plan", "logins_last_30d", "support_tickets", "failed_payments"]]

    recommendations = []
    if overall_churn_rate > 15:
        recommendations.append("Run onboarding and re-engagement nudges for low-activity users.")
    if comparison.loc[True, "support_tickets"] > comparison.loc[False, "support_tickets"]:
        recommendations.append("Prioritize fast resolution for users with repeated support tickets.")
    if comparison.loc[True, "failed_payments"] > comparison.loc[False, "failed_payments"]:
        recommendations.append("Add payment retry alerts and card-update reminders before renewal.")
    if not recommendations:
        recommendations.append("Monitor low-engagement cohorts monthly and offer annual plan options.")

    return {
        "overall_churn_rate_pct": overall_churn_rate,
        "comparison": comparison,
        "by_plan": by_plan,
        "at_risk_active_users": at_risk,
        "recommendations": recommendations,
    }


if __name__ == "__main__":
    sample_customers = [
        {"customer_id": "C001", "plan": "Basic", "billing_cycle": "Monthly", "logins_last_30d": 18, "features_used": 4, "support_tickets": 0, "failed_payments": 0, "monthly_fee_inr": 499, "status": "Active"},
        {"customer_id": "C002", "plan": "Pro", "billing_cycle": "Monthly", "logins_last_30d": 2, "features_used": 1, "support_tickets": 4, "failed_payments": 1, "monthly_fee_inr": 1499, "status": "Cancelled"},
        {"customer_id": "C003", "plan": "Basic", "billing_cycle": "Annual", "logins_last_30d": 14, "features_used": 3, "support_tickets": 1, "failed_payments": 0, "monthly_fee_inr": 399, "status": "Active"},
        {"customer_id": "C004", "plan": "Pro", "billing_cycle": "Monthly", "logins_last_30d": 3, "features_used": 2, "support_tickets": 3, "failed_payments": 1, "monthly_fee_inr": 1499, "status": "Cancelled"},
        {"customer_id": "C005", "plan": "Basic", "billing_cycle": "Monthly", "logins_last_30d": 2, "features_used": 1, "support_tickets": 2, "failed_payments": 1, "monthly_fee_inr": 499, "status": "Active"},
        {"customer_id": "C006", "plan": "Team", "billing_cycle": "Annual", "logins_last_30d": 25, "features_used": 6, "support_tickets": 0, "failed_payments": 0, "monthly_fee_inr": 2999, "status": "Active"},
    ]

    df_customers = pd.DataFrame(sample_customers)
    results = analyze_churn(df_customers)

    print(f"Overall Churn Rate: {results['overall_churn_rate_pct']}%\n")
    print("=== Active (False) vs Churned (True) Averages ===")
    print(results["comparison"].to_string())
    print("\n=== Churn Rate by Plan & Billing Cycle ===")
    print(results["by_plan"].to_string(index=False))
    print("\n=== At-Risk Active Customers ===")
    print(results["at_risk_active_users"].to_string(index=False))
    print("\n=== Retention Suggestions ===")
    for tip in results["recommendations"]:
        print(f"- {tip}")
