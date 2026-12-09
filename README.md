# Elephant Classification

A Streamlit app that classifies elephant images as African or Asian using MobileNetV2. Upload a JPG or PNG to see the predicted class and the model's confidence score.

Run the app locally with Python 3.11.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The app uses the included MobileNetV2 weights and class mapping. The training notebook includes additional CNN and Xception experiments, uses Google Colab and expects a separate training dataset in Google Drive. The separate Xception model is available on the [Releases page](../../releases).

See [Deployment.txt](Deployment.txt) for virtual environment instructions.
