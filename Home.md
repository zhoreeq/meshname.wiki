Welcome to the meshname wiki!

## Bind configuration

```
zone "ygg" {
	type forward;
	forwarders { ::1#53535; };
};

zone "meshname" {
	type forward;
	forwarders { ::1#53535; };
};
```