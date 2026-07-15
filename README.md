# Nails-art-by-cerene-
import streamlit as st st.title("Nail_art by cerene 💅") m=st.selectbox("الموديل",["بسيط (1000)","وسط (1500)","شارجي (2500)"]) p=int(m.split('(')[1][:-1]) s=st.checkbox("أحجار (+500)");l=st.checkbox("طول (+300)") st.subheader(f"السعر: {p+(500*s)+(300*l)} دج") if st.button("اطلبي الآن"):st.write("تواصلي معي بالواتساب!")
