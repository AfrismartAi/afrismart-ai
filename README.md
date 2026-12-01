# afrismart-ai
 AfriSmart AI — Intelligence for Everyone.

import streamlit as st

st.set_page_config(
    page_title="AfriSmart AI",
    page_icon="🚀",
    layout="centered"
)

st.title("🚀 AfriSmart AI")
st.subheader("Intelligence for Everyone")

st.write(
    "Your smart assistant for learning, "
    "business and everyday life."
)

mode = st.selectbox(
    "What would you like help with?",
    [
        "General AI",
        "Business AI",
        "Study AI",
        "Writing AI"
    ]
)

if "messages" not in st.session_state:
    st.session_state.messages = []

for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.write(message["content"])

prompt = st.chat_input("Ask AfriSmart AI anything...")

if prompt:
    st.session_state.messages.append({
        "role": "user",
        "content": prompt
    })

    with st.chat_message("user"):
        st.write(prompt)

    response = (
        f"Welcome to AfriSmart AI! "
        f"You selected {mode}. "
        f"Your question was: {prompt}. "
        "I'm being developed to help you. "
        "My real AI capabilities are coming soon!"
    )

    with st.chat_message("assistant"):
        st.write(response)

    st.session_state.messages.append({
        "role": "assistant",
        "content": response
    })

st.caption("AfriSmart AI © 2026")
