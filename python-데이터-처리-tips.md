

* 데이터 인풋 read in 요령


> df_x = pandas.read_csv('fname')


> xx = numpy.array(df_x)

> 그리고 `xx[::2]`
---

* 데이터 압축


> df.to_pickle('fname') -> fname.pkl`

---

* data augmentation:

> noise_sig = 0.01

> noise =  np.random.normal(0, noise_sig, x_for_plt.shape)

----
* .ipynt file -> .py file 변환

> jupyter nbconvert --to script [YOUR_NOTEBOOK].ipynb
---
* numpy array

> x[1,5] x[1][5] 둘 다 가능
---