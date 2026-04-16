# 6 trụ cột nền tảng khi triển khai hệ thống
### ***Operational Excellence (vận hành hệ thống)***
> Bản chất: không phải “có monitoring”, mà là có thể deploy – vận hành – debug – rollback hệ thống mà không hoảng loạn không
<table>
  <tr>
    <th>AWS sẽ soi gì?</th>
    <th>2 trường hợp</th>
  </tr>
  <tr>
    <td>
      <b>1. Deploy strategy</b>
      <ul>
        <li>Blue/Green hay deploy đè?</li>
        <li>Có CI/CD không?</li>
      </ul>
      <b>2. Observability</b>
      <ul>
        <li>logs có tập trung không?</li>
        <li>metrics + tracing có không?</li>
      </ul>
      <b>3. Incident response</b>
      <ul>
        <li>lỗi xảy ra → biết ngay không?</li>
        <li>có alert không hay user báo mới biết?</li>
      </ul>
    </td>
    <td>
      <b>Fail pattern</b>
      <ul>
        <li>SSH vào server fix bug</li>
        <li>không biết system đang crash ở đâu</li>
        <li>log nằm rải rác</li>
      </ul>
      <b>Pass pattern</b>
      <ul>
        <li>CI/CD (GitHub Actions / CodePipeline)</li>
        <li>CloudWatch logs + metrics</li>
        <li>rollback 1 click</li>
        <li>dashboard theo dõi</li>
      </ul>
    </td>
  </tr>
</table>

### ***Security***
> Bản chất: không phải “có IAM”, mà là không ai ngoài ý muốn có thể chạm vào tài nguyên nhạy cảm
<table>
  <tr>
    <th>AWS sẽ soi gì?</th>
    <th>2 trường hợp</th>
  </tr>
  <tr>
    <td>
      <b>1. Network isolation</b>
      <ul>
        <li>DB có public không?</li>
        <li>private subnet hay public?</li>
      </ul>
      <b>2. IAM design</b>
      <ul>
        <li>least privilege chưa?</li>
        <li>hay full admin role?</li>
      </ul>
      <b>3. Secrets</b>
      <ul>
        <li>password nằm trong code?</li>
        <li>dùng Secrets Manager hay env hardcode?</li>
      </ul>
      <b>4. Data protection</b>
      <ul>
        <li>encryption at rest?</li>
        <li>TLS in transit?</li>
      </ul>
    </td>
    <td>
      <b>Fail pattern</b>
      <ul>
        <li>RDS public endpoint</li>
        <li>Security group mở 0.0.0.0/0</li>
        <li>hardcode DB password</li>
      </ul>
      <b>Pass pattern</b>
      <ul>
        <li>private subnet DB</li>
        <li>IAM role theo service</li>
        <li>AWS Secrets Manager</li>
        <li>encryption enabled</li>
      </ul>
    </td>
  </tr>
</table>

### ***Reliability (khả năng chịu lỗi)***
> Bản chất: hệ thống có sống sót khi một phần chết không
<table>
  <tr>
    <th>AWS sẽ soi gì?</th>
    <th>2 trường hợp</th>
  </tr>
  <tr>
    <td>
      <b>1. Single point of failure?</b>
      <ul>
        <li>1 EC2 chết → app chết?</li>
      </ul>
      <b>2. Multi-AZ?</b>
      <ul>
        <li>DB có failover không?</li>
        <li>hay full admin role?</li>
      </ul>
      <b>3. Recovery?</b>
      <ul>
        <li>backup restore được không?</li>
      </ul>
      <b>4. Retry / resilience?</b>
      <ul>
        <li>service call fail có retry không?</li>
      </ul>
    </td>
    <td>
      <b>Fail pattern</b>
      <ul>
        <li>1 EC2 chạy tất cả</li>
        <li>DB không backup</li>
      </ul>
      <b>Pass pattern</b>
      <ul>
        <li>Multi-AZ RDS</li>
        <li>Auto Scaling group</li>
        <li>health check + restart</li>
      </ul>
    </td>
  </tr>
</table>

### ***Performance Efficiency (hiệu năng)***
> Bản chất: hệ thống có scale đúng cách khi tải tăng không
<table>
  <tr>
    <th>AWS sẽ soi gì?</th>
    <th>2 trường hợp</th>
  </tr>
  <tr>
    <td>
      <b>1. Scaling strategy</b>
      <ul>
        <li>manual scale hay auto scaling?</li>
      </ul>
      <b>2. Bottleneck</b>
      <ul>
        <li>DB có nghẽn không?</li>
        <li>API có cache không?</li>
      </ul>
      <b>3. Right service choice</b>
      <ul>
        <li>dùng EC2 cho job nhỏ có hợp lý không?</li>
      </ul>
    </td>
    <td>
      <b>Fail pattern</b>
      <ul>
        <li>traffic tăng → server chết</li>
        <li>DB bị overload</li>
        <li>không caching</li>
      </ul>
      <b>Pass pattern</b>
      <ul>
        <li>Auto Scaling group</li>
        <li>CloudFront cache</li>
        <li>Redis / ElastiCache</li>
      </ul>
    </td>
  </tr>
</table>

### ***Cost Optimization***
> Bản chất: bạn có đang đốt tiền vô lý không
<table>
  <tr>
    <th>AWS sẽ soi gì?</th>
    <th>2 trường hợp</th>
  </tr>
  <tr>
    <td>      
      <b>1. Over-provision</b>
      <ul>
        <li>server quá to không cần thiết?</li>
      </ul>
      <b>2. Idle resources</b>
      <ul>
        <li>EC2 chạy nhưng không ai dùng?</li>
      </ul>
      <b>3. Wrong architecture</b>
      <ul>
        <li>dùng EKS cho app CRUD đơn giản?</li>
      </ul>
    </td>
    <td>
      <b>Fail pattern</b>
      <ul>
        <li>luôn chạy full capacity</li>
        <li>không scale down</li>
        <li>dùng service quá nặng</li>
      </ul>
      <b>Pass pattern</b>
      <ul>
        <li>auto scaling down/up</li>
        <li>serverless khi phù hợp</li>
        <li>right-sizing</li>
      </ul>
    </td>
  </tr>
</table>

### ***Sustainability***
> Bản chất: dùng tài nguyên cloud hiệu quả, không lãng phí compute
<table>
  <tr>
    <th>AWS sẽ soi gì?</th>
    <th>2 trường hợp</th>
  </tr>
  <tr>
    <td>      
      <ul>
        <li>có idle compute không?</li>
        <li>có batch workload hợp lý không?</li>
        <li>scale theo demand không?</li>
      </ul>
    </td>
    <td>
      <b>Fail pattern</b>
      <ul>
        <li>server chạy 24/7 không cần thiết</li>
        <li>resource dư thừa</li>
      </ul>
      <b>Pass pattern</b>
      <ul>
        <li>event-driven (Lambda / queue)</li>
        <li>scale-to-zero (serverless)</li>
        <li>workload scheduling</li>
      </ul>
    </td>
  </tr>
</table>

### ***Quan trọng nhất***

> **6 trụ cột không phải “6 checklist riêng lẻ” mà là 6 lực kéo ngược nhau:**

- tăng Security → tăng Cost
- tăng Performance → tăng Cost
- tăng Reliability → tăng Complexity
- giảm Cost → giảm Reliability
