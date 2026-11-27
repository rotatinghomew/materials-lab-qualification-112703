# 盲样联测的人员资格证明

两家签发机构、报名测量和资格撤销的本地资料以 JSON 保存，全部身份、系统与输入均为合成。资料服务只回放各参与方提供的事实。

需要 Python 3.11 和 OpenSSL 3。运行 `python3 -m unittest discover -s tests -v` 核对项目资料和本地接入。运行 `python3 replay.py` 启动回放服务，默认监听 `127.0.0.1:8765`。访问 `/streams` 查看资料名称，`/streams/名称` 读取相应资料，`/timeline?through=60` 读取截至演练时刻 60 收到的事件。也可直接读取 `data/` 中的原始文件。

签名来源的核对使用 OpenSSL 3。

## 资料约定

issuers 列出各机构有权签发的资格种类。identity_registrations 由登记方保管，enrollment 是登记方关联同一自然人的号码，不是门岗可用代号。local_person 只在签发机构内唯一。meetings 包含现场人数和各测量类别要求，certificates 是演练签发底账。时间单位为秒，证书有效期左闭右开。timeline 是预约、资格状态源和报到台各自收到的本地观察。
proofs 包含以 Ed25519 签名的原始签发记录及公开验证材料。*.json 是精确的签名字节，*.sig 是二进制签名。签发记录的 holder_key 引用相应持证者的公开钥文件。两家签发者使用各自发布的公钥。proofs 中的原始签发记录由登记方持有，只有为完成本次证明而需要的事实才进入门岗侧。公开材料不含真实人员身份。
