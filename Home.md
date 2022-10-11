Welcome to the overview wiki!
## Layer Architecture
![Layer Architecture](https://cdn-images-1.medium.com/max/800/1*JDYTlK00yg0IlUjZ9-sp7Q.png)

### Layer Architecture with standard features: logging, middleware log tracing, config, data validation
![Layer Architecture with standard features: logging, middleware log tracing, config, data validation](https://cdn-images-1.medium.com/max/800/1*8UjJSv_tW0xBKFXKZu86MA.png)

## Modular
![Modular](https://cdn-images-1.medium.com/max/800/1*BRkCrrb-_Av79QgsqBUkHg.png)
### Architecture with standard features: logging, middleware log tracing, config, data validation
![Architecture with standard features: logging, middleware log tracing, config, data validation](https://cdn-images-1.medium.com/max/800/1*mIN3DUei6Vv1luZ7gGrvUA.png)

## Subscription
![subscription](https://cdn-images-1.medium.com/max/800/1*Y4QUN6QnfmJgaKigcNHbQA.png)

## Importer
### Import flow
#### Import flow without data validation
![Import flow without data validation](https://cdn-images-1.medium.com/max/800/1*u8HiUk2lAEdgc3PAm_svuA.png)
#### Import flow with data validation
![Import flow with data validation](https://cdn-images-1.medium.com/max/800/1*RK_Wzee40zyMBPKogtat7Q.png)

### Architecture
Based on the flow, there are 4 main components (4 main ports):
- Reader. Adapter Sample: File Reader
- Validator. Adapter Sample: Schema Validator
- Transformer. Adapter Samples: Delimiter Transformer, Fix Length Transformer
- Writer. Adapter Samples: SQL Writer, Mongo Writer
![Importer](https://cdn-images-1.medium.com/max/800/1*nMu5_jZJ1omzIB5VK5Lh-w.png)

## Admin
![Modular](https://cdn-images-1.medium.com/max/800/1*V-FnvCIfTfA4JqZmYhVGjQ.png)

## Lowcode
![Components](https://cdn-images-1.medium.com/max/800/1*Go1GwfmpBtVdAUntrR2qyQ.png)
![Business View](https://cdn-images-1.medium.com/max/800/1*h1yBRlCWPUMAvS5Zw5k4ag.png)

