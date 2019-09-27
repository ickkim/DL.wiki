module load python-3.6.6
#virtualenv --system-site-packages edu_python
#source edu_python/bin/activate
module load cuda10.0 cudnn_v7.5.1_cuda10.0 nccl_2.4.7


1. pip install ipykernel

2. python –m ipykernel install -–user -–name edu_python –-display-name “edu_python”

set_saitpip

3. pip install gensim

4. pip install allennlp

5. pip install librosa

6. pip install seaborn

7. cd packages

8. pip install pytorch-transformers-1.1.0-py3-none-any.whl

9. pip install bokeh-1.3.4-py3-none-any.whl

10. cd ..

11. ipython notebook
