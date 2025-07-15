web3
python-dotenv
requests
3 import Web3
import time
import logging
from dotenv import load_dotenv
import json, os

load_dotenv()

w3 = Web3(Web3.HTTPProvider("https://bsc-dataseed.binance.org/"))
logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(message)s")

with open("vaults.json") as f:
    vaults = json.load(f)

def get_balance(addr): return w3.eth.get_balance(addr)
def get_gas(): return w3.to_wei(5, 'gwei')

def sweep(wallet):
    try:
        nonce = w3.eth.get_transaction_count(wallet["watch"])
        balance = get_balance(wallet["watch"])
        gas_price = get_gas()
        cost = 21000 * gas_price
        value = balance - cost
        if value <= 0: return
        tx = {'nonce': nonce, 'to': wallet["safe"], 'value': value, 'gas': 21000, 'gasPrice': gas_price, 'chainId': 56}
        signed = w3.eth.account.sign_transaction(tx, wallet["key"])
        tx_hash = w3.eth.send_raw_transaction(signed.rawTransaction)
        logging.info(f"Sent! TX: {w3.to_hex(tx_hash)}")
    except Exception as e: logging.error(f"Error: {e}")

def monitor():
    logging.info("Guardian started")
    prev = {}
    for w in vaults: prev[w["watch"]] = get_balance(w["watch"])
    while True:
        for w in vaults:
            bal = get_balance(w["watch"])
            if bal > prev[w["watch"]]:
                logging.info(f"Incoming: {w['watch']}")
                sweep(w)
            prev[w["watch"]] = bal
        time.sleep(1)

if __name__ == "__main__":
    monitor()
ICEGOD_DEPLOY_KIT