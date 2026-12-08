# Shifter for TerraMaster TOS

Shifter  ������ TerraMaster TOS ��Ӧ��˵���벿���ĵ���

## Ӧ�ü��

Shifter ��һ���������� NAS �����е�����Ӧ�á�

- ������Ŀ��https://github.com/TobySuch/Shifter
- Docker ����fantajim/shifter:os_1
- ��Ŀ�ֿ⣺https://github.com/waskevin/tnas-app-shifter

## ˫�ܹ�֧��

����Ŀ��˫�ܹ�׼����Ŀ��ƽ̨Ϊ��

- linux/amd64��x86_64��
- linux/arm64��aarch64��

����汾�̶�Ϊ os_1����ʹ�� latest������ǰӦ�ֱ��� amd64 �� arm64 �ڵ���ɾ�����ȡ��������顣

## Docker ����ʾ��

```bash
docker run -d --name shifter --restart unless-stopped -p 5000:5000 \
  -e TZ=Asia/Shanghai -e DEBUG=0 -e ADMIN_ENABLED=1 \
  -e DATABASE=sqlite -e SECRET_KEY=change-me-before-deployment \
  fantajim/shifter:os_1
```

��ǰ�̶������ṩ Web �������� x86_64 �� aarch64 NAS ����֤ HTTP 200��TOS ����ʹ�������˿� 5000������ý��Ŀ¼�� SQLite ���ݿ�Ŀ¼�ֱ�־û��� `/home/app/web/media` �� `/home/app/web/db`���Ա������ͱ��ݡ�

## ����������

- �������Թ̶�����������ĵ�Ϊ׼��`DATABASE=sqlite` ʱ���뱣�� `db` ���ء�
- `media` ���ر����ϴ��ļ���`db` ���ر��� SQLite ���ݿ⡣
- ���ڲֿ⡢����� compose �ļ���д�����롢���ƺ�˽Կ��
- ���ݾ�ʹ�ó־û�Ŀ¼��ж��ʱ���û�ѡ������ɾ����

## �Ϲ���ά��

- ��Դ��������Ŀ�� Docker Hub ����
- �汾���̶��汾��ǩ�����ʱ����˵����
- Ȩ�ޣ�Ĭ�ϲ�ʹ�� privileged �� host network��
- ����֤���� Shifter ������Ŀ����֤Ϊ׼��

## �������

- ���Σ�https://github.com/TobySuch/Shifter
- ����https://hub.docker.com/r/fantajim/shifter

## �ֿ��ļ�

- README.md����Ŀ˵����˫�ܹ�����˵����
- app-metadata.json�����񡢰汾�ͼܹ�Ԫ���ݡ�
- docker-compose.yml��������������ʾ����

## �ֿ��ļ�˵��

`README.md` Ϊ�û�˵����`docker-compose.yml` Ϊ�������ã�`app-metadata.json` ΪӦ��Ԫ���ݣ������ļ���Ӧ��ʵ��Ŀ¼�ṩ��
