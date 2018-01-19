package com.utils;

import java.math.BigDecimal;
import java.util.Random;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.beans.response.RandIntResponse;

/**
 * 
 * @author 吴倡权
 * @Time 2018年1月2日 下午3:30:53
 */
public class MathUtil {

	static Random random = new Random();
	static {
		random.setSeed(System.currentTimeMillis());
	}
	private static final Double MONEY_RANGE = 0.01;
	private static Logger logger = LoggerFactory.getLogger(MathUtil.class);

	/**
	 * 比较2个金额是否相等
	 * 
	 * @param d1
	 * @param d2
	 * @return
	 */
	public static Boolean equals(Double value, Double valueTow) {
		Double result = Math.abs(valueTow);
		if (result < MONEY_RANGE) {
			return true;
		} else {
			return false;
		}
	}

	/**
	 * 将double数据转换成int同时乘以100
	 * 
	 * @author 吴倡权
	 * @Time 2018年1月9日 上午9:32:00
	 * @Todo TODO
	 */
	public static int getDoubleToInt(double value) {
		int valueInt = 0;
		Double doubleValue = null;
		try {
			doubleValue = value * 100;
			valueInt = doubleValue.intValue();
		} catch (Exception e) {
			logger.error("===将double数据转换成int异常===");
			e.printStackTrace();
			valueInt = 0;
		}
		return valueInt;

	}

	/**
	 * 将整数的double型数据转换成int，去掉小数点后的数据
	 * 
	 * @author 吴倡权
	 * @Time 2018年1月15日 下午3:21:33
	 * @Todo TODO
	 */
	public static int getMaxDoubleToInt(Double value) {
		int doubleToInt = 0;
		try {
			doubleToInt = value.intValue();
			System.out.println(doubleToInt);
		} catch (Exception e) {
			e.getSuppressed();
			logger.error("===将整数的double型数据转换成int异常===");
			doubleToInt = 0;
		}
		return doubleToInt;

	}

	/**
	 * 把int转化成double同时除以100
	 * 
	 * @author 吴倡权
	 * @Time 2018年1月9日 下午1:57:42
	 * @Todo TODO
	 */
	public static String getIntToDoubleString(int value) {
		double valueDouble = value;
		valueDouble = valueDouble/100;
		String vauleString = "0.00";
		try {
		vauleString = String.valueOf(valueDouble);
		} catch (Exception e) {
			logger.error("===将int数据转换成double异常===");
			e.printStackTrace();
			vauleString = "0.00";
		}
		return vauleString;
	}

	/**
	 * 四舍五入 double数据保留几位小数
	 * 
	 * @author 吴倡权
	 * @Time 2018年1月9日 上午9:39:21
	 * @Todo TODO
	 */
	public static double getDoubleDecimal(double value, int count) {
		BigDecimal b = new BigDecimal(value);
		double doubleDecimal = 0;
		try {
			doubleDecimal = b.setScale(count, BigDecimal.ROUND_HALF_UP).doubleValue();
		} catch (Exception e) {
			doubleDecimal = 0.00;
		}
		return doubleDecimal;
	}

	/**
	 * String转成int同时乘以100
	 * 
	 * @author 吴倡权
	 * @Time 2018年1月9日 下午9:02:14
	 * @Todo TODO
	 */
	public static int getStringToDoubleInt(String value) {
		int valueInt = 0;
		try {
			Double tDouble = Double.valueOf(value).doubleValue() * 100;
			valueInt = tDouble.intValue();
		} catch (Exception e) {
			valueInt = 0;
			e.getSuppressed();
		}
		return valueInt;
	}
	
	/**
	 * String转成int
	 * @author 吴倡权
	 * @Time 2018年1月9日 下午9:02:14
	 * @Todo TODO
	 */
	public static int getStringToInt(String value) {
		int valueInt = 0;
		try {
			valueInt = new Integer(value);
		} catch (Exception e) {
			valueInt = 0;
			e.getSuppressed();
		}
		return valueInt;
	}

	/**
	 * 最小金额,最大金额,剩余总金额,总红包数,当前是第几个人
	 * 
	 * @author 吴倡权
	 * @Time 2018年1月9日 下午3:49:02 返回红包 剩余总金额，第几个人抢的，抢了多少钱
	 * @return RandIntResponse
	 */
	public static RandIntResponse getRandInt(int min, int max, int total, int num, int i) {
		RandIntResponse randIntResponse = new RandIntResponse();
		int surplusTotal = 0;
		if (num < 1) {
			return randIntResponse;
		}
		if (num == 1) {
			System.out.printf("第%d个人拿到红包数为：%s", num, total);
			randIntResponse.setMoney(total);
			randIntResponse.setSort(i);
			surplusTotal = 0;
			randIntResponse.setSurplusTotal(surplusTotal);
			return randIntResponse;
		}
		if (num == i) {
			System.out.printf("第%d个人拿到红包数为：%s", num, total);
			randIntResponse.setMoney(total);
			randIntResponse.setSort(i);
			surplusTotal = 0;
			randIntResponse.setSurplusTotal(surplusTotal);
			return randIntResponse;
		}
		int k = 0, monney = 0;
		int total_money = total;
		max = total_money - min * (num - i);
		k = ((num - i) / 2);
		if (num - i <= 2) {
			k = num - i;
		}
		max = max / k;
		Random random = new Random();
		monney = random.nextInt(max) % (max - min + 1) + min;
		total_money = total_money - monney;
		System.out.printf("第%d个人拿到红包数为：%s,余额：%s \n", i, monney, total_money);
		randIntResponse.setMoney(monney);
		randIntResponse.setSort(i);
		surplusTotal = total_money;
		randIntResponse.setSurplusTotal(surplusTotal);
		return randIntResponse;
	}
	
	/**
	 * 
	 * @param total
	 *            红包总额
	 * @param count
	 *            红包个数
	 * @param max
	 *            每个小红包的最大额
	 * @param min
	 *            每个小红包的最小额
	 * @return 存放生成的每个小红包的值的数组
	 */
	public static RandResponse generateRand(long total, int count, long max, long min) {
		long sendMoney = max * count;
		long average = total / count;
		long surplus = 0; 
		RandResponse  randResponse = new RandResponse();
		if (average > max || min > max || average < min) {
			return null;
		}
		if (sendMoney < total) {
			surplus = total - sendMoney;
			total = sendMoney;
		}
		long[] result = generate(total, count, max, min);
		randResponse.setResult(result);
		randResponse.setSurplus(surplus);
		return randResponse;
		}

	/**
	 * 
	 * @param total
	 *            红包总额
	 * @param count
	 *            红包个数
	 * @param max
	 *            每个小红包的最大额
	 * @param min
	 *            每个小红包的最小额
	 * @return 存放生成的每个小红包的值的数组
	 */
	public static long[] generate(long total, int count, long max, long min) {
		long[] result = new long[count];
		long average = total / count;
		/**
		 *  这样的随机数的概率实际改变了，产生大数的可能性要比产生小数的概率要小。
		 *	这样就实现了大部分红包的值在平均数附近。大红包和小红包比较少。
		 */

		for (int i = 0; i < result.length; i++) {
			// 因为小红包的数量通常是要比大红包的数量要多的，因为这里的概率要调换过来。
			// 当随机数>平均值，则产生小红包
			// 当随机数<平均值，则产生大红包
			if (nextLong(min, max) > average) {
				// 在平均线上减钱
				// long temp = min + sqrt(nextLong(range1));
				long temp = min + xRandom(min, average);
				result[i] = temp;
				total -= temp;
			} else {
				// 在平均线上加钱
				// long temp = max - sqrt(nextLong(range2));
				long temp = max - xRandom(average, max);
				result[i] = temp;
				total -= temp;
			}
		}
		// 如果还有余钱，则尝试加到小红包里，如果加不进去，则尝试下一个。
		long oldTotal = total;
		while (total > 0) {
			for (int i = 0; i < result.length; i++) {
				if (total > 0 && result[i] < max) {
					result[i]++;
					total--;
					if (total == 0) {
						break;
					}
				}
			}
			if (oldTotal == total) {
				break;
			}
		}
		// 如果钱是负数了，还得从已生成的小红包中抽取回来
		oldTotal = total;
		while (total < 0) {
			for (int i = 0; i < result.length; i++) {
				if (total < 0 && result[i] > min) {
					result[i]--;
					total++;
					if (total == 0) {
						break;
					}
				}
				
			}
			if (oldTotal == total) {
				break;
			}
		}
		if (total != 0) {
			return null;
		}
		return result;
	}

	static long sqrt(long n) {
		return (long) Math.sqrt(n);
	}

	static long sqr(long n) {
		return n * n;
	}

	static long nextLong(long n) {
		if (n == 0) {
			return n;
		}
		return random.nextInt((int) n);
	}

	static long nextLong(long min, long max) {
		return random.nextInt((int) (max - min + 1)) + min;
	}

	/**
	 * 生产min和max之间的随机数，但是概率不是平均的，从min到max方向概率逐渐加大。
	 * 先平方，然后产生一个平方值范围内的随机数，再开方，这样就产生了一种“膨胀”再“收缩”的效果。
	 * 
	 * @param min
	 * @param max
	 * @return
	 */
	static long xRandom(long min, long max) {
		return sqrt(nextLong(sqr(max - min)));
	}
}

