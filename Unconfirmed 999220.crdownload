
import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt

# 1. CẤU HÌNH TRANG WEB
st.set_page_config(
    page_title="Quản lý điểm sinh viên",
    page_icon="📚",
    layout="wide"
)

# 2. TẠO DỮ LIỆU
data = {
    "Ho_ten": [
        "Tran Thien An ",
        "Mai Phuong Ngoc Han ",
        " Nguyen Nhat Huy ",
        " Nguyen Dang Khoa ",
        "Nguyen Thanh Nha ",
        " Duong Minh Sang ",
        " Tran Thi Ngoc Tran ",
        "Tran Doan Thao Tran ",
        "Tran Ngoc Vang ",
        "Nguyen Thi Tuong Vy "
    ],
    " Chuyen_can": [9,9,8,7,5,6,9,6,7,8],
    "Giua_ky": [9,8,7,6,10,9,7,8,9,6],
    "Cuoi_ky": [6,7,5,9,8,9,9,7,8,5]
}

df = pd.DataFrame(data)

# 3. TÍNH ĐIỂM TỔNG KẾT
df["Tong_ket"] = (
    0.2 * df[" Chuyen_can"]
    + 0.3 * df["Giua_ky"]
    + 0.5 * df["Cuoi_ky"]
).round(2)

# 4. XẾP LOẠI
def xep_loai(diem):
    if diem >= 8.5:
        return "Giỏi"
    elif diem >= 7:
        return "Khá"
    elif diem >= 5:
        return "Trung bình"
    else:
        return "Yếu"

df["Xep_loai"] = df["Tong_ket"].apply(xep_loai)

# 5. TIÊU ĐỀ WEBSITE
st.title("📚 QUẢN LÝ ĐIỂM SINH VIÊN")

st.write("Ứng dụng quản lý điểm sinh viên bằng Python và Streamlit")

st.divider()

# 6. HIỂN THỊ BẢNG ĐIỂM
st.subheader("1. Bảng điểm sinh viên")

st.dataframe(
    df.rename(columns={
        "Ho_ten": "Họ tên",
        "Chuyen_can": "Chuyên cần",
        "Giua_ky": "Giữa kỳ",
        "Cuoi_ky": "Cuối kỳ",
        "Tong_ket": "Tổng kết",
        "Xep_loai": "Xếp loại"
    }),
    use_container_width=True
)

# 7. THỐNG KÊ
st.subheader("2. Thống kê kết quả học tập")

diem_tb = df["Tong_ket"].mean()

sv_max = df.loc[df["Tong_ket"].idxmax()]
sv_min = df.loc[df["Tong_ket"].idxmin()]

so_sv_dat = (df["Tong_ket"] >= 5).sum()

col1, col2, col3, col4 = st.columns(4)

col1.metric("Điểm trung bình", round(diem_tb, 2))
col2.metric("Điểm cao nhất", sv_max["Tong_ket"])
col3.metric("Điểm thấp nhất", sv_min["Tong_ket"])
col4.metric("Số sinh viên đạt", so_sv_dat)

st.write("Sinh viên cao nhất:", sv_max["Ho_ten"])
st.write("Sinh viên thấp nhất:", sv_min["Ho_ten"])

st.divider()

# 8. CHỌN SINH VIÊN
st.subheader("3. Tra cứu điểm sinh viên")

ten_sv = st.selectbox(
    "Chọn sinh viên:",
    df["Ho_ten"]
)

sv = df[df["Ho_ten"] == ten_sv].iloc[0]

st.write("Họ tên:", sv["Ho_ten"])
st.write("Điểm chuyên cần:", sv["Chuyen_can"])
st.write("Điểm giữa kỳ:", sv["Giua_ky"])
st.write("Điểm cuối kỳ:", sv["Cuoi_ky"])
st.write("Điểm tổng kết:", sv["Tong_ket"])
st.write("Xếp loại:", sv["Xep_loai"])

st.divider()

# 9. VẼ BIỂU ĐỒ
st.subheader("4. Biểu đồ điểm tổng kết")

fig, ax = plt.subplots(figsize=(12, 5))

ax.bar(df["Ho_ten"], df["Tong_ket"], color="skyblue")

ax.set_title("BIỂU ĐỒ ĐIỂM TỔNG KẾT SINH VIÊN")
ax.set_xlabel("Họ tên")
ax.set_ylabel("Điểm tổng kết")
ax.set_ylim(0, 10)

plt.xticks(rotation=45, ha="right")
plt.tight_layout()

st.pyplot(fig)
plt.close(fig)

st.divider()

# 10. THÔNG TIN NGƯỜI TẠO
st.caption("Người thực hiện: Nguyễn Văn A | MSSV: 123456789")
