# readme
#!/usr/bin/env python3
import argparse
import asyncio
import aiohttp
import re
import sys
import statistics
from pathlib import Path


URL_PATTERN = re.compile(r"^https?://[^\s/$.?#].[^\s]*$")


def parse_args():
    parser = argparse.ArgumentParser(
        description="HTTP benchmarking tool"
    )
    group = parser.add_mutually_exclusive_group(required=True)
    group.add_argument("-H", "--hosts", type=str,
                       help="Список хостов через запятую (пример: https://ya.ru,https://google.com)")
    group.add_argument("-F", "--file", type=str,
                       help="Файл со списком хостов (по одному в строке)")
    parser.add_argument("-C", "--count", type=int, default=1,
                        help="Количество запросов на каждый хост (по умолчанию 1)")
    parser.add_argument("-O", "--output", type=str,
                        help="Файл для сохранения вывода")
    return parser.parse_args()


def validate_hosts(hosts):
    valid = []
    for h in hosts:
        if not URL_PATTERN.match(h):
            print(f"[!] Неверный формат адреса: {h}", file=sys.stderr)
            continue
        valid.append(h)
    return valid


async def fetch(session, url):
    try:
        async with session.get(url) as response:
            status = response.status
            if 400 <= status < 600:
                return ("failed", None)  # Ошибка сервера или клиента
            return ("success", await response.read())
    except Exception:
        return ("error", None)


async def bench_host(host, count):
    times = []
    success = failed = errors = 0
    timeout = aiohttp.ClientTimeout(total=10)

    async with aiohttp.ClientSession(timeout=timeout) as session:
        tasks = []
        for _ in range(count):
            tasks.append(measure_request(session, host))

        results = await asyncio.gather(*tasks)

        for status, elapsed in results:
            if status == "success":
                success += 1
                times.append(elapsed)
            elif status == "failed":
                failed += 1
            else:
                errors += 1

    if times:
        min_t = min(times)
        max_t = max(times)
        avg_t = statistics.mean(times)
    else:
        min_t = max_t = avg_t = None

    return {
        "Host": host,
        "Success": success,
        "Failed": failed,
        "Errors": errors,
        "Min": f"{min_t:.3f}s" if min_t else "-",
        "Max": f"{max_t:.3f}s" if max_t else "-",
        "Avg": f"{avg_t:.3f}s" if avg_t else "-",
    }


async def measure_request(session, url):
    import time
    start = time.perf_counter()
    status, _ = await fetch(session, url)
    elapsed = time.perf_counter() - start
    return (status, elapsed if status == "success" else None)


def format_results(results):
    lines = []
    for res in results:
        lines.append(f"=== {res['Host']} ===")
        lines.append(f"Success: {res['Success']}")
        lines.append(f"Failed:  {res['Failed']}")
        lines.append(f"Errors:  {res['Errors']}")
        lines.append(f"Min:     {res['Min']}")
        lines.append(f"Max:     {res['Max']}")
        lines.append(f"Avg:     {res['Avg']}")
        lines.append("")
    return "\n".join(lines)


async def main():
    args = parse_args()

    # Проверка count
    if args.count <= 0:
        print("[!] Параметр count должен быть положительным числом", file=sys.stderr)
        sys.exit(1)

    # Получение списка хостов
    if args.hosts:
        hosts = args.hosts.split(",")
    else:
        try:
            hosts = Path(args.file).read_text(encoding="utf-8").splitlines()
        except Exception as e:
            print(f"[!] Ошибка чтения файла {args.file}: {e}", file=sys.stderr)
            sys.exit(1)

    hosts = validate_hosts(hosts)
    if not hosts:
        print("[!] Нет валидных хостов для тестирования", file=sys.stderr)
        sys.exit(1)

    # Бенчмарк
    results = await asyncio.gather(*(bench_host(h, args.count) for h in hosts))
    output_text = format_results(results)

    if args.output:
        try:
            Path(args.output).write_text(output_text, encoding="utf-8")
        except Exception as e:
            print(f"[!] Ошибка записи в файл {args.output}: {e}", file=sys.stderr)
            sys.exit(1)
    else:
        print(output_text)


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        print("\nПрервано пользователем.")

