# Normal flow

[demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/262983596-4e70818b-0ec1-4866-9e04-c28136245d7a.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240708%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240708T084549Z&X-Amz-Expires=300&X-Amz-Signature=a1afd42b57d16fe6abe8b6f5bc5fd9e48a514b174b4da33fc632599264877b59&X-Amz-SignedHeaders=host&actor_id=51451931&key_id=0&repo_id=470138007)


# Overselling protection

## Before overselling protection supported = without payment session confirmation
[Demo](https://github.com/user-attachments/assets/8893c550-c6fd-4598-831e-5c6cfa0f80f0)

- **5** order created for **2** stocks with **3** overselling = **-3** stocks from **5** browser tabs.

## After overselling protection supported = with payment session confirmation
[Demo](https://github.com/user-attachments/assets/3a2cd28c-0814-42f3-8fb6-7d18a7e26801)

- **2** order created for **2** stocks with **0** overselling = **0** stocks from **5** browser tabs. (**20+** browser tab test made 0 overselling too.)
- [Implementation details](../blob/master/docs/session_confirmation_process.md)