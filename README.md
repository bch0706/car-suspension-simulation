import streamlit as st
import numpy as np
import matplotlib.pyplot as plt

# 화면 제목
st.title("자동차 서스펜션 감쇠진동 시뮬레이션")
st.write("미분방정식을 이용하여 자동차 차체의 진동 변화를 분석합니다.")

# 자동차의 물리적 조건
m = 300
k = 15000
x0 = 0.1
v0 = 0

# 감쇠 계수 조절
c = st.slider(
    "감쇠 계수 (Ns/m)",
    min_value=0,
    max_value=5000,
    value=1000,
    step=100
)

# 임계 감쇠 계수
critical = 2 * np.sqrt(m * k)

st.write(f"현재 감쇠 계수: {c} Ns/m")
st.write(f"임계 감쇠 계수: {critical:.2f} Ns/m")

# 시간 설정
dt = 0.002
time = np.arange(0, 8 + dt, dt)

# 운동방정식의 가속도
def acceleration(x, v):
    return -(c * v + k * x) / m

# 초기 상태
x = x0
v = v0
displacement = []

# 4차 룽게-쿠타 수치적분
for t in time:
    displacement.append(x)

    a1 = v
    b1 = acceleration(x, v)

    a2 = v + dt * b1 / 2
    b2 = acceleration(x + dt * a1 / 2, v + dt * b1 / 2)

    a3 = v + dt * b2 / 2
    b3 = acceleration(x + dt * a2 / 2, v + dt * b2 / 2)

    a4 = v + dt * b3
    b4 = acceleration(x + dt * a3, v + dt * b3)

    x += dt * (a1 + 2*a2 + 2*a3 + a4) / 6
    v += dt * (b1 + 2*b2 + 2*b3 + b4) / 6

# 그래프
fig, ax = plt.subplots(figsize=(10, 5))

ax.plot(time, displacement, label=f"c = {c}")
ax.axhline(0, color="gray", linewidth=0.8)

ax.set_title("Damped Oscillation of Car Suspension")
ax.set_xlabel("Time (s)")
ax.set_ylabel("Displacement (m)")
ax.grid(True)
ax.legend()

st.pyplot(fig)

# 결과 해석
st.subheader("시뮬레이션 결과")

if c == 0:
    st.write("감쇠가 없어 진동이 지속됩니다.")
elif c < critical:
    st.write("감쇠진동 상태입니다. 진동이 반복되면서 점차 감소합니다.")
elif c <= critical + 1:
    st.write("임계 감쇠 상태입니다. 진동 없이 빠르게 평형 위치로 돌아갑니다.")
else:
    st.write("과감쇠 상태입니다. 진동 없이 평형 위치로 천천히 돌아갑니다.")

st.info(
    "이 시뮬레이션은 자동차 서스펜션을 질량-스프링-댐퍼 "
    "시스템으로 단순화한 모델입니다."
)
